---
title: Your breakpoint test stops before the real limit
date: 2026-12-24
summary: Most breakpoint tests abort at the first threshold breach. That's the knee, not the cliff. Here's how to push ramping-arrival-rate until saturation, correlate k6 metrics with system telemetry, and find the actual capacity boundary.
description: Breakpoint testing with k6 ramping-arrival-rate, thresholds, and resource saturation analysis to find true system limits.
tags: Performance, k6, Capacity Planning, Observability
linkedin: |
  Your breakpoint test passes at 500 RPS. Production falls over at 600. The test found the knee — where latency starts climbing — not the cliff where throughput collapses.
  
  The fix: run k6 ramping-arrival-rate with long stages, disable abortOnFail, and correlate achieved throughput vs arrival rate. The cliff is where achieved drops below arrival and in-flight requests explode. Tag each stage, collect system metrics at 10s resolution, and you'll know exactly which resource saturated.
  
  Safe operating limit is 70% of the cliff, not the knee.
  
  What's the biggest gap between your test limits and production reality?
---
Your load test passes every threshold at 500 requests per second. You ship the release. Two hours later production hits a metastable failure at 600 RPS because the database connection pool exhausted and retry storms amplified latency tenfold. The test never found the cliff because it stopped at the knee.

A breakpoint test should answer one question: at what sustained arrival rate does the system saturate a critical resource and latency diverges? Most teams configure a ramp, set a p99 threshold, enable abortOnFail, and call it done. That finds the knee — the point where latency starts climbing — not the cliff where throughput collapses. The difference is the difference between a safe operating limit and a production outage.

## The knee is not the cliff

In queueing theory the knee is the utilisation level where queueing delay becomes non-negligible. For an M/M/1 queue the response time formula is R = S / (1 - U) where S is service time and U is utilisation. At 50 percent utilisation R is 2S. At 90 percent R is 10S. The curve is flat then vertical. The knee sits around 70 to 80 percent utilisation. The cliff is where U approaches 1 and the queue grows without bound.

A threshold on p99 latency at 500 ms will trigger somewhere on that curve. If your service time is 50 ms the threshold fires at roughly 90 percent utilisation. That is the knee. The system can still absorb burst traffic. The cliff arrives when the saturated resource — CPU, database connections, network bandwidth, kernel locks — hits a hard limit and throughput drops while latency spikes. You need to see both.

## Ramping arrival rate until failure

k6's ramping-arrival-rate executor is the right tool because it controls the *arrival* rate not the virtual user count. Arrival rate maps directly to Little's Law: L = λW. If you hold λ constant and W grows the in-flight request count L grows. That is exactly what you want to observe.

```javascript
export const options = {
  scenarios: {
    breakpoint: {
      executor: 'ramping-arrival-rate',
      startRate: 100,
      timeUnit: '1m',
      preAllocatedVUs: 2000,
      maxVUs: 5000,
      stages: [
        { target: 200, duration: '5m' },
        { target: 400, duration: '5m' },
        { target: 600, duration: '5m' },
        { target: 800, duration: '5m' },
        { target: 1000, duration: '5m' },
        { target: 1200, duration: '5m' },
        { target: 1400, duration: '5m' }
      ]
    }
  }
};
```

Key settings: preAllocatedVUs must exceed the peak in-flight requests you expect at the highest rate. At 1400 RPS with a 30 second p99 you need 42,000 VUs. Set maxVUs higher. The stage duration must be long enough for the system to reach steady state at each step. Five minutes is a minimum for JVM warmup, connection pool stabilisation, and cache fill. Shorter stages measure transient behaviour not capacity.

## Thresholds with abortOnFail are a trap

```javascript
export const options = {
  thresholds: {
    'http_req_duration{type:api}': ['p(99)<500'],
    'http_req_failed{type:api}': ['rate<0.01']
  }
};
```

If you add `abortOnFail: true` the test stops at the first stage where p99 exceeds 500 ms. You learn the knee. You do not learn the cliff. Remove abortOnFail. Let the test run through every stage. Capture the full latency curve. The cliff reveals itself when throughput plateaus or drops while arrival rate keeps climbing. That is the saturation point.

Instead of aborting, tag each stage and emit a custom metric:

```javascript
export function handleSummary(data) {
  const stage = data.metrics['http_req_duration'];
  // correlate with stage tags
  return {
    'stdout': textSummary(data, { indent: ' ', enableColors: true }),
    'summary.json': JSON.stringify(data)
  };
}
```

## Telling the knee from the cliff in the data

Plot two series: achieved throughput (http_reqs per second) and p99 latency. The knee is where p99 inflects upward. The cliff is where achieved throughput diverges from arrival rate.

| Arrival rate (RPS) | Achieved (RPS) | p50 (ms) | p99 (ms) | In-flight | Saturation signal |
|--------------------|----------------|----------|----------|-----------|-------------------|
| 200                | 200            | 45       | 80       | 1,600     | CPU 30%           |
| 400                | 400            | 48       | 95       | 3,200     | CPU 55%           |
| 600                | 595            | 55       | 180      | 10,700    | CPU 78%, GC pauses |
| 800                | 720            | 85       | 1,200    | 28,800    | DB pool 95%       |
| 1000               | 680            | 210      | 8,500    | 68,000    | **Cliff**         |
| 1200               | 410            | 1,800    | timeout  | 120,000   | Retry storm       |

The cliff row is where achieved throughput drops below arrival rate and in-flight requests explode. That is the true limit. In this example the safe operating limit with headroom is 600 RPS. The cliff is 800 RPS. The knee was at 600 RPS where p99 jumped from 95 to 180 ms.

## Recording which resource saturated at each step

k6 alone cannot tell you *why* the cliff happened. You need correlated system telemetry. The minimal set:

- **CPU**: per-core utilisation, steal time, CFS quota throttling (container environments)
- **Memory**: heap usage, GC pause duration, OOM kills
- **Network**: TCP retransmits, socket queue drops, bandwidth saturation
- **Disk**: iowait, queue depth, latency percentiles
- **Database**: active connections, queue depth, lock waits, replication lag
- **Application runtime**: thread pool queue depth, rejected executions, safepoint bias (JVM)

Collect these at 10 second resolution minimum. Align timestamps with k6 stage boundaries. The saturation signal column in the table above comes from this correlation.

A practical pattern: run the breakpoint test against a staging environment instrumented with Prometheus node exporter, cAdvisor, and application metrics. Use a recording rule to compute per-stage averages:

```promql
# CPU saturation per 5m stage
avg_over_time(container_cpu_usage_seconds_total:rate5m[5m])
  by (stage, instance)

# Database connection pool utilisation
max_over_time(pg_stat_activity_count[5m]) / max_over_time(pg_settings_max_connections[5m])
```

Tag each k6 stage with a label so you can join in Grafana or export to a notebook. The stage label comes from the executor's `stage` tag in the metrics output.

## Checklist for a breakpoint test that finds the cliff

- [ ] Use ramping-arrival-rate with stages long enough for steady state (5 minutes minimum)
- [ ] Set preAllocatedVUs and maxVUs to cover peak in-flight at highest arrival rate
- [ ] Disable abortOnFail on thresholds; let the test run to completion
- [ ] Define thresholds for visibility not abortion (p99, error rate, throughput)
- [ ] Emit stage-tagged custom metrics for post-hoc correlation
- [ ] Collect system telemetry at 10s resolution covering CPU, memory, network, disk, database, runtime
- [ ] Align telemetry windows with k6 stage boundaries
- [ ] Plot achieved throughput vs arrival rate; the divergence is the cliff
- [ ] Identify the saturated resource at the cliff stage
- [ ] Set the safe operating limit at 70 percent of the cliff arrival rate

## What to do with the result

The cliff arrival rate is your hard capacity boundary. The knee is where you start burning error budget. Run the test after every change that touches the critical path: database schema, query optimisation, thread pool sizing, cache strategy, instance type. A 10 percent shift in the cliff is a regression or an improvement worth knowing.

If the cliff moves left after a deploy you have a capacity regression. If the saturated resource changes — from CPU to database connections — your bottleneck migrated. That is normal. The test tells you where to invest optimisation effort next.

Stop treating breakpoint tests as pass/fail gates. They are capacity calibration instruments. The output is a number: the maximum sustainable arrival rate before throughput collapses. Everything else is context for the next optimisation cycle.
