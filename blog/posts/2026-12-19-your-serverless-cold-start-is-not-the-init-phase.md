---
title: Your serverless cold start is not the init phase
date: 2026-12-19
summary: Cold starts hide in downstream connection pools, concurrency limits and snapshot restore latency. Measure each layer before you optimise the wrong one.
description: Deep dive on serverless cold starts: init phase, provisioned concurrency, SnapStart, concurrency limits and downstream exhaustion.
tags: Performance, Serverless, AWS Lambda, Observability
linkedin: |
  Your Lambda p99 is 8 seconds but InitDuration says 120 ms. The cold start is not the init phase.
  
  It's the concurrency limit queueing 900 requests because burst only gives 8 instances per second. It's the 200 microVMs each opening a 10-connection pool and exhausting RDS max_connections. It's SnapStart restore latency you didn't measure because you only looked at InitDuration.
  
  Add these fields to every log line: queue time, restore time, db pool acquire time, http client acquire time. Split your p99 by component. The fix is usually RDS Proxy, reserved concurrency sizing, or a shared HTTP client — not more memory.
  
  What layer owns your tail latency right now?
---
Your load test shows p99 latency at 200 ms. The same endpoint in production hits 8 seconds at 3 am when traffic wakes up. The function code has not changed. The init duration metric reports 120 ms. Something else is adding 7.8 seconds and it is not the runtime initialisation.

Cold start is a label applied to several distinct latency sources. The init phase — runtime bootstrap, dependency loading, static initialisation — is only the first. Provisioned concurrency and SnapStart move or hide that phase. Concurrency limits queue invocations before they reach your code. Downstream connection pools exhaust when hundreds of microVMs wake simultaneously. Each layer has a different signature and a different fix.

## The init phase is measurable and bounded

Init duration is the time from microVM start to the first instruction of your handler. AWS reports it as `InitDuration` in the platform logs. For a typical Node.js function with 15 MB of dependencies it is 80 to 200 ms. For a 120 MB Java uber-jar it can exceed 2 seconds. The distribution is tight because the work is deterministic: file system reads, module parsing, class loading.

You can see the exact breakdown with AWS Lambda Extensions or by instrumenting the runtime yourself. A common pattern is to log timestamps at module load, at database client construction, at the first query. The gap between the last import and the first handler line is your real init cost.

Provisioned concurrency keeps microVMs warm so init runs before traffic arrives. You pay for the warm instances whether they serve requests or not. The trade-off is cost versus tail latency. If your traffic pattern has predictable ramps — batch jobs at 2 am, marketing push at 9 am — schedule provisioned concurrency to scale up 10 minutes before the ramp. The `GetProvisionedConcurrencyConfig` API returns `Status: READY` when the pool is fully initialised.

## SnapStart moves init to publish time

SnapStart (Java 11+, 17, 21) snapshots the memory state after init completes. On first invoke the microVM restores from that snapshot. Restore latency is typically 100 to 300 ms versus 1 to 3 seconds for full init. The mechanism uses Firecracker snapshots and a copy-on-write memory file. The restored process continues from the snapshot point with the same heap, same JIT compiled code, same open file descriptors.

Two caveats. First, any state captured in the snapshot becomes shared across invocations. Random seeds, connection objects, cached credentials — all are duplicated. You must register a `beforeSnapshot` hook to close connections and a `afterRestore` hook to reopen them. Second, SnapStart does not eliminate cold starts. It replaces init latency with restore latency. If your p99 target is 50 ms the restore tail still breaks it.

## Concurrency limits queue before your code runs

AWS enforces two limits. Account concurrency limit (default 1000) caps simultaneous invocations across all functions. Reserved concurrency dedicates a slice to a specific function. When either limit is hit new invocations are throttled and return 429. The caller sees a `TooManyRequestsException`. The invocation never reaches your handler so `InitDuration` and `Duration` are not recorded.

Burst concurrency allows a function to exceed its reserved limit by up to 500 instances per minute in most regions. After the burst the function is rate limited to the reserved concurrency. If your traffic spike is faster than 500 new instances per minute the excess queues at the service frontend. The queue time is invisible to CloudWatch metrics. You detect it by correlating `Throttles` with upstream latency — API Gateway `Latency` or ALB `TargetResponseTime` will show the wait.

A typical case: reserved concurrency set to 50. Traffic jumps from 10 to 200 req/s. The first 50 execute. The next 450 burst over 60 seconds. The remaining 100 req/s are throttled. Upstream latency grows linearly as the queue backs up. The fix is either raise reserved concurrency or implement client-side retry with jitter and a circuit breaker.

## Downstream connection exhaustion is the silent killer

This is the layer most teams miss. Each microVM that cold starts creates its own connection pool to RDS, ElastiCache, DocumentDB, or an external API. If 200 microVMs wake in the same second and each opens a 10 connection pool you demand 2000 connections instantly. RDS `max_connections` defaults to a few thousand. The database rejects new connections. Your function retries. Latency spikes.

The signature is distinct from init latency. `InitDuration` is low. `Duration` is high. Database `DatabaseConnections` metric spikes then flatlines at the limit. Application logs show `connection timeout` or `pool exhausted`. The fix is not more Lambda concurrency. It is connection pooling architecture.

Use RDS Proxy for MySQL and PostgreSQL. It multiplexes thousands of Lambda connections onto a few hundred database connections. For Redis use a sidecar proxy like `redis-proxy` or move to ElastiCache serverless which handles connection scaling. For HTTP dependencies configure a shared HTTP client with connection limits and timeouts. In Node.js `undici` with `Pool` options. In Java `HttpClient` with `connectionPool`. In Go `http.DefaultTransport` with `MaxIdleConnsPerHost`.

## How to attribute latency to the right layer

Add structured logging with these fields on every invocation:

```json
{
  "requestId": "$AWS_LAMBDA_REQUEST_ID",
  "initDurationMs": 120,
  "restoreDurationMs": 0,
  "handlerStartEpochMs": 1725000000123,
  "dbPoolAcquireMs": 45,
  "dbQueryMs": 12,
  "httpClientAcquireMs": 8,
  "totalDurationMs": 195
}
```

`restoreDurationMs` is non-zero only for SnapStart. Capture it in the `afterRestore` hook. `handlerStartEpochMs` lets you compute queue time: `handlerStartEpochMs - requestArrivalEpochMs`. If queue time is high you have a concurrency limit problem. If `dbPoolAcquireMs` spikes when `initDurationMs` is low you have connection exhaustion.

Build a dashboard that splits p99 by these components. A typical breakdown for a Java function with SnapStart at 3 am wake-up:

| Component | p50 (ms) | p99 (ms) |
|-----------|----------|----------|
| Queue (throttle) | 0 | 4200 |
| Restore | 180 | 320 |
| Handler (excl downstream) | 15 | 40 |
| DB pool acquire | 5 | 3800 |
| DB query | 8 | 25 |
| Total | 208 | 8385 |

The p99 is dominated by queue time and DB pool acquire. Optimising the handler or adding provisioned concurrency would not move the needle.

## Decision checklist

- **Init > 500 ms and traffic unpredictable** → Provisioned concurrency with scheduled scaling
- **Init > 1 s, Java runtime, predictable publish cadence** → SnapStart with before/after hooks
- **Throttles > 0 at peak** → Raise reserved concurrency or request account limit increase
- **DB connections spike at cold start** → RDS Proxy or connection pool sizing (max 5 per microVM)
- **External API timeouts at cold start** → Shared HTTP client with circuit breaker
- **p99 queue time > 1 s** → Client-side retry with exponential backoff and jitter

## The maths of burst scaling

Burst allowance is 500 instances per minute per function per region. That is 8.33 instances per second. If your cold start rate exceeds this the service frontend queues. Little's Law applies: `L = λ × W`. Queue length `L` equals arrival rate `λ` times wait time `W`. If 100 req/s arrive and only 8.33/s can start, `L` grows by 91.67 per second. After 10 seconds the queue holds 917 requests. Average wait `W = L / λ = 9.17 s`. The p99 wait is higher because the queue is not FIFO at the microVM level.

Provisioned concurrency bypasses the burst limit because instances are already running. The cost is `provisioned_concurrency × duration × memory_GB × $0.0000000167` per GB-second (US-East-1). For 100 provisioned instances at 1 GB for a full month: `100 × 2,592,000 × 1 × 0.0000000167 = $4.33` per month plus request charges. Compare to the revenue loss of 8 second p99.

## What not to do

Do not increase function memory solely to speed up init. Memory scales CPU proportionally. A 128 MB function gets 1/64 vCPU. A 10,240 MB function gets 6 vCPU. Init is often I/O bound (loading JARs, node_modules) not CPU bound. The speedup plateaus at 2 to 3 GB. Measure first.

Do not set reserved concurrency to the account limit. One misbehaving function starves the others. Use per-function reserved concurrency and monitor `ConcurrentExecutions` per function.

Do not rely on `InitDuration` alone. It misses queue time, restore time, and downstream contention. The only complete view is end-to-end tracing with the breakdown fields above.

Cold start is a systems problem not a function problem. The init phase is the easiest to measure and the easiest to fix. The downstream effects are where the real latency lives. Instrument each layer. Attribute the p99. Fix the component that actually owns the tail.
