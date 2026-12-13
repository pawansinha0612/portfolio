---
title: Little's Law is your pool sizing calculator
date: 2026-12-22
summary: Use L = λW to size thread pools, connection pools and in-flight limits, then verify your load test isn't lying to you.
description: Apply Little's Law to size pools and validate load test consistency with worked examples.
tags: Performance, Capacity Planning, k6, JMeter
linkedin: |
  Your load test passes. Production fails. The gap? Little's Law.
  
  L = λW isn't just for virtual users. It sizes thread pools (threads = throughput × p99 latency), connection pools (connections = throughput × borrow time), and tells you the minimum in-flight slots your load generator needs.
  
  Run the sanity check: reported_concurrency should equal throughput × average_latency within 15%. If it doesn't, you have coordinated omission, think time contamination, or a measurement mismatch. Fix the test before you trust the results.
  
  One concrete takeaway: before any test, calculate required_in_flight = target_rps × p99_latency_seconds. If your VU cap or thread pool is lower, the test physically cannot hit the target.
  
  What's the biggest Little's Law violation you've caught in a load test?
---
Your load test reports 2000 requests per second with a p99 latency of 50 ms. The thread pool is set to 200. The maths says you need 100 threads. Something is wrong and the test will pass while production fails.

Little's Law (L = λW) is the most underused tool in performance engineering. Everyone knows it for virtual user calculations. Few apply it to thread pools, connection pools, or in-flight request limits. Even fewer use it to catch coordinated omission or configuration drift inside their own load tests. This post shows how to do both.

## The law in three forms

Little's Law states that the long-term average number of items in a stable system (L) equals the long-term average arrival rate (λ) multiplied by the average time an item spends in the system (W). For performance engineering we care about three specific forms:

- **Concurrency form**: L = λ × W where L is in-flight requests, λ is throughput (requests/second), W is response time (seconds)
- **Thread pool form**: threads = throughput × (service time + queue wait)
- **Connection pool form**: connections = throughput × (borrow time + return overhead)

The law assumes a stable system — arrival rate equals departure rate, no requests dropped, work conservation. Your load test violates this constantly. That is the point.

## Sizing a thread pool with real numbers

Say a service handles 500 requests per second at steady state. The p50 service time is 40 ms. The p99 is 180 ms. You want the thread pool to absorb the p99 without queuing.

Threads needed = 500 × 0.180 = 90 threads.

Round up to 100 for headroom. If you configure 200 threads you waste memory and context switches. If you configure 50 you queue requests and latency balloons.

Now add the queue. If the thread pool has a bounded queue of 50 and you keep 100 threads, the maximum in-flight work is 150. At 500 rps the average wait before rejection is 150 / 500 = 300 ms. That is your tail latency floor.

## Sizing a database connection pool

A typical pattern: application borrows a connection, runs a query, returns it. Borrow time includes network round-trip, authentication, and statement preparation. Say:

- Throughput: 300 queries/second
- Average borrow-to-return time: 25 ms (p50)
- p99 borrow-to-return: 80 ms

Connections = 300 × 0.080 = 24. Set the pool to 30. Monitor `HikariPool-1 - Pool stats` or equivalent. If `activeConnections` hits the max and `awaitingConnections` grows, the pool is undersized.

Do not size by `maxPoolSize = CPU cores × 2`. That rule of thumb ignores latency. A slow query at 500 ms needs 150 connections at 300 rps. The CPU rule gives you 32. You will exhaust the pool.

## In-flight limits on the client side

k6, JMeter, and Gatling all let you limit virtual users or concurrent iterations. That limit is L. If you set 1000 VUs and each iteration takes 2 seconds, your maximum throughput is 1000 / 2 = 500 rps. You cannot exceed it no matter how many VUs you add.

Conversely, if you need 2000 rps and the p99 latency is 1.5 seconds, you need at least 2000 × 1.5 = 3000 in-flight slots. If your tool caps at 1000 VUs, the test is physically incapable of reaching the target. The tool will report success while throttling itself.

Check this before every run:

```
required_in_flight = target_throughput × p99_latency_seconds
if configured_vus < required_in_flight:
    fail("VU cap below Little's Law minimum")
```

## Detecting coordinated omission with Little's Law

Coordinated omission (Gil Tene) happens when the load generator waits for a response before sending the next request, but the measurement only records completed requests. The arrival rate λ drops during latency spikes, so L = λW stays deceptively low.

You catch it by comparing two measurements of L:

1. **Observed concurrency**: average in-flight requests recorded by the load tool
2. **Calculated concurrency**: reported_throughput × reported_average_latency

If observed > calculated by more than 10%, the tool is hiding time. The missing time is the coordinated omission gap.

Example: k6 reports 1000 rps, avg latency 100 ms. Calculated L = 100. But the VU count shows 200 active VUs. The extra 100 VUs are stuck waiting. The real throughput during the spike was lower. The real latency was higher. The test lies.

Fix: use open-model arrival rates (k6 `ramping-arrival-rate`, JMeter `Constant Throughput Timer`) and record latency with `http_req_duration` including wait time. Or run a separate closed-model test and compare.

## Checking load test internal consistency

Every load test report should pass a Little's Law sanity check. Pull three numbers from the summary:

- Throughput (requests/second)
- Average latency (seconds)
- Average concurrent users or threads (in-flight)

Compute: `throughput × latency`. Compare to reported concurrency.

| Metric | Value |
|--------|-------|
| Throughput | 1200 rps |
| Avg latency | 0.085 s |
| Calculated L | 102 |
| Reported VUs | 100 |
| Difference | 2% |

A 2% difference is noise. A 40% difference means one of three things:

1. The test used closed model with think time — concurrency includes think time, latency does not
2. Coordinated omission — latency undercounts wait time
3. The tool reports peak concurrency but average throughput

Identify which. Do not publish the report until you know.

## Queueing theory context: when the law bends

Little's Law holds for any stable system. It does not require Poisson arrivals or exponential service times. But it breaks when:

- **System is not stable**: ramp-up, ramp-down, or step changes. Only apply it to the steady-state window.
- **Work is not conserved**: requests dropped, rejected, or timed out before measurement. The departure rate λ is lower than arrival rate.
- **Multiple classes mixed**: read and write paths with different latencies. Apply per class.

For metastable failure analysis (the system enters a degraded mode where latency grows and throughput collapses), Little's Law explains the collapse: as W grows, L grows. If L hits a hard limit (thread pool, connection pool, file descriptors), new work queues or rejects. Throughput λ drops. The system stabilises at a lower throughput with higher latency — a metastable state.

## Practical checklist for your next test

- [ ] Calculate required in-flight = target_throughput × p99_latency
- [ ] Verify thread pool size ≥ required_in_flight (or queue + threads ≥ required_in_flight)
- [ ] Verify connection pool size ≥ throughput × p99_borrow_time
- [ ] Verify load tool VU/iteration cap ≥ required_in_flight
- [ ] Run steady state for at least 10 × p99_latency
- [ ] Extract throughput, avg latency, avg concurrency from steady window
- [ ] Assert |reported_concurrency - (throughput × latency)| / reported_concurrency < 0.15
- [ ] If failed, classify: think time, coordinated omission, or measurement mismatch
- [ ] Fix the test configuration, not the application

## One formula, three decisions

Little's Law is not a capacity planning model. It is a consistency check. Use it to:

1. Size pools before you deploy
2. Size load generator capacity before you run
3. Validate the test after you run

If the numbers do not close, the test is wrong. Fix the test. Then fix the system.
