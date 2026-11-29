---
title: Cloud migration: baseline first or you're guessing
date: 2026-12-09
summary: Most teams lift-and-shift then wonder why latency doubled. The fix is a rigorous on-prem baseline, equivalent workload replay, and accounting for every new network hop and managed-service quota before right-sizing.
description: Performance migration plan: baseline, workload replay, network hops, managed-service limits, right-sizing.
tags: Performance, Cloud, Migration, k6
linkedin: |
  Your cloud migration passed smoke tests. Monday morning p99 tripled. The cause? You never measured the on-prem baseline, so you couldn't see the three new network hops and the managed-proxy connection limit that kicked in at peak.
  
  The fix: capture HDR histograms on-prem first, replay real traffic in staging, map every hop with tcptraceroute, load-test managed-service quotas at 1.5× peak, then right-size with a three-instance comparison table.
  
  What is the one metric your team always forgets to baseline before a migration?
---
Your migration window closes on Sunday. The lift-and-shift is done, the smoke tests pass, and the team calls it green. Monday morning the p99 latency on the payments API jumps from 120 ms to 480 ms. The on-prem baseline you skipped would have told you the database now sits two VPC hops and a managed-proxy layer away from the app tier.

A cloud migration without a performance baseline is not a migration. It is a hope strategy. You cannot right-size what you never measured, and you cannot prove equivalence when the network topology, queueing behaviour, and resource quotas have all changed at once. This post walks through the plan I give teams before they cut over: capture a defensible on-prem baseline, replay an equivalent workload in the target environment, map every new hop, validate managed-service limits, then iterate on sizing with data.

## Baseline first: what to capture and how

You need a repeatable, version-controlled baseline that covers the full request path. Start with the golden signals for every service: latency percentiles (p50, p90, p99, p999), error rate, throughput, and saturation (CPU, memory, disk I/O, network). Capture them under three load profiles: idle, typical peak, and a sustained 1.5× peak for at least 30 minutes to expose queueing effects.

Use a load generator that records coordinated-omission-free histograms. k6 with the `--summary-export` flag or Vegeta with `-rate=0` for open-loop runs both work. Store the raw HDR histogram files, not just the aggregated percentiles. You will need them later to merge and compare distributions statistically.

On the infrastructure side, collect:

- OS-level metrics via `pidstat -d -r -u 1`, `iostat -xmt 1`, `sar -n DEV 1`
- JVM or Go runtime metrics: GC pause histograms, thread pool queue depths, goroutine counts
- Database metrics: `pg_stat_statements` or `sys.dm_exec_query_stats`, wait event breakdown, buffer pool hit ratio
- Network: `tcpretrans`, `ss -s`, and a packet capture of a representative 5-minute window

Tag every metric with the git commit, build number, and environment label. If you cannot reproduce the exact load shape from production traffic, replay a sanitised pcaps or use a traffic mirroring tool like GoReplay or Istio mirroring to generate the baseline workload.

## Equivalent workload: replay not synthetic

Synthetic scripts that hit `/health` and a handful of CRUD endpoints do not exercise the same code paths as real traffic. They miss cache-warming patterns, connection-pool contention, and the long-tail requests that dominate p99.

Replay production traffic instead. Capture 24 hours of request headers, bodies, and timing from your API gateway or load balancer. Strip PII, then replay at the original arrival-rate distribution using k6's `open` model with a pre-generated arrival-schedule file:

```json
{
  "scenarios": {
    "replay": {
      "executor": "ramping-arrival-rate",
      "startRate": 0,
      "timeUnit": "1s",
      "preAllocatedVUs": 200,
      "maxVUs": 1000,
      "stages": [
        { "target": 1200, "duration": "5m" },
        { "target": 1200, "duration": "30m" }
      ],
      "exec": "replay"
    }
  }
}
```

Feed each VU a line from a newline-delimited JSON file containing method, path, headers, and body. This preserves the think-time distribution and request-mix ratios that drive real resource utilisation. Run the same replay against on-prem and the cloud staging environment. Compare the merged HDR histograms with a two-sample Kolmogorov-Smirnov test; a p-value below 0.01 means the distributions differ in a statistically significant way.

## New network hops: count them, measure them

Every managed service inserts a proxy layer. An AWS ALB adds 1–2 ms. RDS Proxy adds another 0.5–1.5 ms. A Cloud SQL Auth Proxy sidecar adds 0.3–0.8 ms per query. Cross-AZ latency in the same region averages 0.8–1.2 ms but can spike to 5 ms during control-plane events. VPC peering or Transit Gateway adds another hop.

Map the full path: client → CDN → WAF → ALB → target group → sidecar proxy → service → sidecar proxy → RDS Proxy → database. That is seven hops before the storage engine. Run `tcptraceroute` from the service pod to the database endpoint under load and capture the RTT histogram. Compare it to the on-prem `tcptraceroute` from app server to database host. The difference is your network tax.

If the tax exceeds 20 % of your latency budget, you have three levers: co-locate in the same AZ, enable RDS Proxy connection pooling to amortise handshake cost, or move the hot path to a cached read-replica. Document the hop count and measured RTT in your migration runbook so the next team does not rediscover it.

## Managed-service limits: the quotas you will hit

Managed services enforce hard limits that on-prem never had. AWS RDS max_connections scales with instance class: db.r6g.xlarge allows 2,388 connections, db.r6g.2xlarge allows 5,370. Aurora Serverless v2 scales ACU but caps at 128 ACU by default. ElastiCache Redis cluster-mode disabled has a 90-node limit. Cloud SQL caps at 500 GB storage per instance unless you request an increase.

Before cutover, load-test each managed service at 1.5× your projected peak connections and throughput. Watch for:

- `Connection refused` or `Too many connections` errors
- Throttling metrics: `DatabaseConnectionsBorrowed` vs `DatabaseConnectionsAvailable` in CloudWatch
- Storage autoscaling latency: the 15-minute cooldown before additional IOPS provision
- Backup window I/O freeze: measure p99 during the snapshot window

Create a quota-increase request ticket for every limit within 20 % of your projected peak. Attach the load-test evidence. Cloud providers approve faster when you show the numbers.

## Right-sizing: iterate with the baseline as your compass

Lift-and-shift sizing (same vCPU, same RAM) is a starting hypothesis, not a conclusion. Cloud CPUs are often newer generations with different frequency and cache topology. Memory bandwidth per vCPU differs. Hypervisor scheduling introduces steal time that `top` reports as `st`.

Run the equivalent workload replay against three instance sizes: the lift-and-shift size, one size down, and one size up. Plot throughput vs cost per hour. The knee of the curve is your right-sized instance. Use the baseline histograms to verify that p99 and p999 stay within 10 % of the on-prem baseline at the chosen size.

Automate this with a CI job that runs nightly against a staging environment. Feed the results into a simple decision table:

| Instance | Hourly cost | p99 latency | p999 latency | CPU saturation | Verdict |
|----------|-------------|-------------|--------------|----------------|---------|
| r6g.xlarge | $0.252 | 135 ms | 420 ms | 68 % | Candidate |
| r6g.large | $0.126 | 198 ms | 710 ms | 92 % | Rejected |
| r6g.2xlarge | $0.504 | 112 ms | 310 ms | 41 % | Over-provisioned |

Pick the smallest instance that meets the latency SLO with headroom for a 30 % traffic spike. Document the decision and the evidence. When the next feature adds load, you have a baseline to re-run the sizing exercise.

## Checklist before cutover

- [ ] On-prem baseline captured: histograms, OS metrics, DB metrics, network traces
- [ ] Traffic replay script version-controlled and parameterised for environment
- [ ] Replay run against cloud staging; KS test p-value > 0.01 vs on-prem baseline
- [ ] Every network hop identified and RTT measured under load
- [ ] Managed-service quotas load-tested at 1.5× peak; increase requests filed
- [ ] Right-sizing matrix completed for at least three instance sizes
- [ ] Rollback plan tested: DNS cutover rehearsal with 5 % traffic shadow

Migration is not a weekend event. It is a measurement campaign that starts weeks before the cutover and continues until the new baseline is stable. Skip the baseline and you are not migrating. You are gambling.

---

*Pawan Sinha is a Melbourne-based performance engineer who helps teams build reliable load-testing pipelines and migrate workloads without surprise latency regressions.*
