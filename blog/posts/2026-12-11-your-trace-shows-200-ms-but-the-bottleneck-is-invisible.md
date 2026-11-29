---
title: Your trace shows 200 ms but the bottleneck is invisible
date: 2026-12-11
summary: Span duration hides contention. Critical path and self time reveal the real bottleneck. Head vs tail sampling changes what you can even see.
description: Distributed tracing bottleneck analysis: critical path, self time, sampling trade-offs for performance engineers
tags: Performance, Observability, Distributed Tracing
linkedin: |
  Your trace UI highlights the 200 ms root span. The bottleneck is a 50 ms lock inside a 30 ms child span. Wall duration lies. Critical path and self time tell the truth.
  
  One takeaway: compute self time (span duration minus union of child intervals) and find the critical path through that metric. The longest wall span is usually just waiting for children.
  
  If you're still head sampling at 1 %, you're not seeing your p99 traces. Tail sampling with a latency threshold is the only way to capture the critical path reliably.
  
  How do you compute critical path today — TraceQL, custom pipeline, or something else?
---
Your load test reports p99 latency of 200 ms. The trace shows a chain of spans adding up to 180 ms. You optimise the slowest span. The p99 barely moves. The real bottleneck was 50 ms of lock contention inside a span that reported 30 ms total. Span duration measures wall time. Critical path measures the longest dependent chain. Self time measures what the span itself did, minus children. They are not the same thing.

## Critical path is not the longest span

A trace is a directed acyclic graph of spans. Each span has a start time, end time, and parent reference. The critical path is the path through that graph with the largest sum of **self time**. Self time is span duration minus the sum of child span durations. If a parent starts at 0 ms, ends at 100 ms, and has two children that run sequentially from 10-40 ms and 40-80 ms, the parent self time is 20 ms (0-10 and 80-100). The critical path might run through one child, not the parent.

Most UIs highlight the longest span by wall duration. That span often contains mostly waiting for children. The actual bottleneck is the span with the highest self time on the critical path. In a fan-out pattern where a parent fires ten parallel children, the parent wall duration equals the slowest child. Its self time is near zero. Optimising the parent does nothing. You must find the slowest child on the critical path.

**Worked example**. Imagine a request:
- Span A (root): 0-200 ms
  - Span B: 10-80 ms (self 70 ms)
  - Span C: 80-180 ms (self 100 ms)
  - Span D: 10-180 ms (self 0 ms, two children)
    - Span D1: 10-100 ms (self 90 ms)
    - Span D2: 100-180 ms (self 80 ms)

Wall durations: A=200, B=70, C=100, D=170, D1=90, D2=80. Longest wall span is A. Critical path is A→C (self 200 ms) or A→D→D1 (self 190 ms). The bottleneck is C at 100 ms self time. Optimising B or D1 helps less.

## Self time requires accurate child accounting

Self time = span duration - Σ child durations. This assumes children are non-overlapping and fully contained. In reality children overlap (parallelism), span clocks drift (NTP skew), and instrumentation misses spans (uninstrumented libraries). Overlapping children make self time negative if you naively subtract. The correct formula uses the union of child intervals:

```
self_time = span_duration - measure(union_of_child_intervals)
```

OpenTelemetry SDKs do not compute this for you. The collector can, via the `spanmetrics` processor or a custom processor that builds the interval union. Jaeger and Zipkin UIs show wall duration only. Tempo with TraceQL can compute self time at query time:

```traceql
{ span.self_time > 50ms }
```

But TraceQL self_time is experimental and assumes no clock skew. If your services run on different VMs without PTP or chrony with sub-millisecond accuracy, child intervals can appear outside parent boundaries. The union measure then exceeds span duration. Clamp at zero and flag the trace for clock investigation.

## Head sampling discards the critical path

Head sampling decides at the trace start whether to record. A 1 % head sampler keeps 1 % of traces uniformly. The critical path of a slow request is no more likely to be sampled than a fast request. If your p99 is 1 in 100 requests, a 1 % head sampler captures roughly 1 in 10,000 p99 traces. You will not see the bottleneck.

Tail sampling decides after the trace completes, based on latency, errors, or attributes. You can keep 100 % of traces over 500 ms, 10 % of traces with errors, and 0.1 % of the rest. The collector buffers spans in memory or Redis until the trace ends or a timeout fires. This adds infrastructure cost and latency to the sampling decision, but it guarantees you see the slow requests.

**Trade-off table**

| Dimension | Head sampling | Tail sampling |
|---|---|---|
| Infrastructure | Low (decision at SDK) | High (buffer, state, timeout) |
| Latency impact | Near zero | Small (buffer flush) |
| p99 visibility | Poor (probabilistic) | Excellent (deterministic) |
| Error visibility | Good (if error attribute set early) | Excellent |
| Cost at scale | Linear with traffic | Sub-linear (keeps only interesting) |
| Clock skew tolerance | High (no join needed) | Low (must assemble full trace) |

For performance work, tail sampling is mandatory. Head sampling is for cost control on high-volume, low-value traffic. Run both: head sample at 0.1 % for baseline, tail sample at 100 % for latency > p90 threshold. The OpenTelemetry Collector `tailsampling` processor supports composite policies:

```yaml
processors:
  tailsampling:
    decision_wait: 30s
    num_traces: 50000
    expected_new_traces_per_sec: 10000
    policy:
      - name: slow-traces
        type: latency
        latency:
          threshold_ms: 500
      - name: error-traces
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: baseline
        type: probabilistic
        probabilistic:
          sampling_percentage: 0.1
```

Adjust `decision_wait` to your 99th percentile trace duration. Too short and you drop slow traces before they complete. Too long and memory balloons.

## Coordinated omission in trace data

Coordinated omission (Gil Tene) applies to tracing too. If your sampler drops traces when the system is overloaded, the remaining traces show a healthier system. Tail sampling with a fixed buffer drops new traces when the buffer fills. Under load, the buffer fills with slow traces, and new fast traces are dropped. The sampled set skews slow. The fix is priority sampling: assign each trace a priority (inverse of latency, or error > slow > normal) and drop lowest priority when full. The collector `tailsampling` processor does not yet support priority drop. You need a custom processor or a downstream system like Grafana Tempo's `traces-generator` with priority queue.

## Detecting the bottleneck from traces

1. **Query for high self time**: `traceql { span.self_time > 100ms }` in Tempo. In Jaeger, use the spanmetrics Prometheus export: `histogram_quantile(0.99, sum by (le, operation) (rate(span_self_time_bucket[5m])))`.
2. **Find critical path programmatically**: Export traces to Parquet, load into DuckDB or ClickHouse, run a recursive CTE that computes self time and critical path per trace. The query is ~50 lines. Run it nightly.
3. **Correlate with off-CPU time**: If self time is high but CPU is low, the span is blocked (lock, I/O, GC safepoint). Attach eBPF profiles (PySpy, async-profiler) to the same service. Match by trace ID via OpenTelemetry `profiling` signal (experimental).
4. **Check for missing spans**: If parent self time is suspiciously high and children don't account for it, you have an instrumentation gap. Common culprits: database drivers without context propagation, thread pool executors, async frameworks that lose context.

## Checklist for your next trace review

- [ ] Compute self time for every span on the critical path, not wall duration.
- [ ] Verify clock sync across services (max offset < 1 ms).
- [ ] Confirm tail sampling keeps 100 % of p99 traces.
- [ ] Ensure buffer size and decision_wait cover your p99 trace duration.
- [ ] Export spanmetrics with self_time buckets to Prometheus.
- [ ] Join traces with continuous profiling data for off-CPU analysis.
- [ ] Audit instrumentation coverage: every RPC, DB call, queue publish, lock acquire.

## The maths behind the visibility

Little's Law: L = λW. In tracing, λ is trace arrival rate, W is trace duration, L is concurrent traces in the tail sampler buffer. If λ = 10,000 traces/s and p99 W = 30 s, L = 300,000 traces. At 2 KB per span × 10 spans = 20 KB/trace, that's 6 GB RAM. Provision accordingly. If you cannot, lower the latency threshold or increase `decision_wait` and accept some late drops.

Gunther's Universal Scalability Law reminds us that contention (σ) and coherency (κ) grow with concurrency. The critical path self time is where σ lives. Span wall duration hides it behind parallelism. Self time exposes it.

Stop looking at the longest span. Start measuring self time on the critical path with tail sampling that actually keeps the slow requests.
