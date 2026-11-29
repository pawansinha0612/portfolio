---
title: Your queue is unbounded and it's killing your tail latency
date: 2026-12-05
summary: Unbounded queues hide overload until cascading failure hits. Learn bounded queues, load shedding, AIMD, gradient limiters and CoDel to keep p99 honest.
description: Backpressure patterns: bounded queues, load shedding, AIMD, gradient limiters, CoDel for adaptive concurrency control.
tags: Performance, SRE, Concurrency, Queueing
linkedin: |
  Your load test says p99 is 120 ms. Production p99 is 9 seconds. The difference is an unbounded queue hiding overload until cascading failure hits.
  
  Bound the queue. Reject early. Shed low priority first. Control concurrency with AIMD or gradient limiters. Manage queue delay with CoDel. The math is simple: bound = throughput × max_wait. For 2000 req/s and 100 ms SLO that's 200 slots. Burst of 30k requests gets rejected in 50 ms not queued for 10 seconds.
  
  One concrete takeaway: add a hard queue bound this week and export rejection rate. Alert when it exceeds 1 percent. That signal saves you from the 3 am OOM page.
  
  What's your current queue bound and how did you size it?
---
Your load test reports p99 at 120 ms. Production p99 is 9 seconds. The queue absorbed the burst during the test but in production the same burst sits in memory for minutes while GC pauses and thread contention compound. Requests time out at the client. The caller retries. Load doubles. The service OOMs.

Unbounded queues are a latency lie. They trade tail latency for throughput until the trade breaks. A bounded queue with explicit backpressure makes overload visible at the source. This post covers five patterns that keep concurrency adaptive and queues honest: hard bounds with rejection, load shedding priorities, AIMD concurrency control, gradient-based limiters and CoDel queue management.

## The problem with unbounded queues

An unbounded queue decouples arrival rate from service rate. When arrival exceeds service the queue grows. Little's Law (L = λW) says average queue length equals arrival rate times average wait time. If λ > μ the queue grows without bound. Wait time grows linearly with queue depth. The p99 latency becomes a function of queue depth not service time.

Coordinated omission makes this worse. Most load generators measure latency only for completed requests. Requests stuck in the queue are not measured. The reported p99 reflects only the lucky requests that finished before the queue drained. The real p99 includes the requests that timed out or are still waiting. Gil Tene showed this gap can be orders of magnitude.

A bounded queue of size N caps wait time at N / μ. When the queue is full the producer receives a signal: reject, block or shed. The signal propagates upstream. The caller can retry with backoff, fail fast or shed load. The system stays in a known state.

## Hard bounds and rejection strategies

Set the queue capacity to the maximum wait time you tolerate at peak throughput. If your service processes 1000 requests per second and you tolerate 100 ms max queue wait the bound is 100 requests. In code:

```java
// Java example using ArrayBlockingQueue
BlockingQueue<Request> queue = new ArrayBlockingQueue<>(100);

public void submit(Request req) {
    boolean offered = queue.offer(req, 0, TimeUnit.MILLISECONDS);
    if (!offered) {
        metrics.increment("queue.rejected");
        throw new RejectedExecutionException("Queue full");
    }
}
```

The caller sees rejection immediately. It can return 429 Too Many Requests with a Retry-After header. The client backs off. Load drops. The queue drains. Latency returns to baseline.

Three rejection policies cover most cases:

| Policy | Behaviour | Use when |
|--------|-----------|----------|
| Reject immediately | Return error to caller | Latency SLO is strict, caller can retry |
| Block with timeout | Producer waits up to T ms | Caller cannot retry, brief bursts expected |
| Drop tail | Discard newest request | Ingress traffic, newest request least valuable |

Drop tail sounds wrong but for ingress it protects the requests already in the queue. The newest arrival has the least invested work.

## Load shedding with priority

Not all requests are equal. Payment authorisation is worth more than analytics ping. Assign a priority at ingress. When the queue reaches a high watermark shed low priority work first.

```go
// Go sketch: priority queue with watermark shedding
type Request struct {
    Priority int // 1 = high, 2 = medium, 3 = low
    Payload  interface{}
}

func (s *Server) handle(req Request) {
    if s.queue.Len() > s.highWatermark && req.Priority > 1 {
        metrics.Inc("shed.low_priority")
        return // shed
    }
    s.queue.Push(req)
}
```

Set high watermark at 70 percent of capacity. Medium priority sheds at 85 percent. High priority only sheds at 95 percent. This keeps critical path latency stable while absorbing burst on best-effort traffic.

## AIMD for concurrency control

Additive Increase Multiplicative Decrease (AIMD) comes from TCP congestion control. Apply it to the concurrency limit (max in-flight requests). Increase the limit slowly when latency is healthy. Cut it sharply when latency degrades.

```python
# Python sketch: AIMD concurrency limiter
class AIMDLimiter:
    def __init__(self, min_conc=10, max_conc=500, target_latency_ms=50):
        self.concurrency = min_conc
        self.min_conc = min_conc
        self.max_conc = max_conc
        self.target = target_latency_ms

    def record(self, latency_ms):
        if latency_ms < self.target:
            self.concurrency = min(self.concurrency + 1, self.max_conc)
        else:
            self.concurrency = max(self.concurrency // 2, self.min_conc)

    def acquire(self):
        return self.semaphore.acquire()
```

Start at a safe minimum. Add one slot per successful request batch. Halve on any latency violation. The multiplier (0.5) is aggressive. Some teams use 0.7 for smoother recovery. The additive step (1) is conservative. Increase by sqrt(concurrency) for faster ramp under sustained load.

AIMD reacts to symptom (latency) not cause (queue depth). It works well when the service is the bottleneck. It oscillates when the bottleneck shifts between CPU, lock contention and GC. Combine with a queue depth signal for faster reaction.

## Gradient-based adaptive concurrency

Google's adaptive concurrency limit (from the "Adaptive Concurrency Control" paper) uses the gradient of latency with respect to concurrency. Measure latency at current concurrency L(c). Measure latency at c+1. The gradient g = (L(c+1) - L(c)) / 1. If g > 0 latency is rising with concurrency. Decrease limit. If g < 0 latency is falling. Increase limit.

```go
// Go sketch: gradient limiter
func (g *GradientLimiter) Update(latency time.Duration) {
    g.samples = append(g.samples, latency)
    if len(g.samples) < g.window {
        return
    }
    // compute gradient over last two windows
    prev := avg(g.samples[:g.window/2])
    curr := avg(g.samples[g.window/2:])
    grad := float64(curr - prev) / float64(g.window/2)
    
    if grad > g.threshold {
        g.limit = max(g.limit - g.step, g.min)
    } else if grad < -g.threshold {
        g.limit = min(g.limit + g.step, g.max)
    }
    g.samples = g.samples[g.window/2:]
}
```

The gradient filters noise better than a single latency sample. It detects the knee of the latency curve before the queue builds. The threshold tunes sensitivity. Start with threshold = 0.1 ms per concurrency unit. Step = 5 percent of current limit.

Gradient limiters assume latency is a convex function of concurrency. This holds for CPU-bound services with queueing. It breaks when GC pauses or lock contention create step functions. In those cases fall back to AIMD.

## CoDel queue management

Controlled Delay (CoDel) manages queue delay not queue length. It distinguishes between good queue (transient burst) and bad queue (persistent overload). CoDel tracks the minimum sojourn time (time in queue) over a sliding interval. If the minimum exceeds a target (default 5 ms) for a sustained interval (default 100 ms) it drops packets.

Applied to request queues: measure sojourn time per request. Maintain a rolling minimum over 100 ms windows. If minimum sojourn > 5 ms for consecutive intervals start dropping incoming requests. Drop probability increases with each interval until minimum sojourn falls below target.

```java
// Java sketch: CoDel-inspired queue manager
class CoDelQueue {
    private static final long TARGET_NS = 5_000_000L; // 5 ms
    private static final long INTERVAL_NS = 100_000_000L; // 100 ms
    
    private long intervalStart = System.nanoTime();
    private long minSojourn = Long.MAX_VALUE;
    private int dropCount = 0;
    
    public boolean tryEnqueue(Request req) {
        long now = System.nanoTime();
        long sojourn = now - req.enqueueTime;
        
        if (sojourn < minSojourn) minSojourn = sojourn;
        
        if (now - intervalStart > INTERVAL_NS) {
            if (minSojourn > TARGET_NS) {
                dropCount++;
                double dropProb = 1.0 - Math.pow(0.5, dropCount);
                if (Math.random() < dropProb) {
                    return false; // drop
                }
            } else {
                dropCount = 0;
            }
            intervalStart = now;
            minSojourn = Long.MAX_VALUE;
        }
        return queue.offer(req);
    }
}
```

CoDel drops head or tail depending on policy. Dropping head (oldest) reduces sojourn for remaining requests faster. Dropping tail protects work already done. For request queues drop head when sojourn exceeds 2x target.

CoDel needs no configuration for traffic pattern. It adapts to any arrival rate. The 5 ms target assumes your service time is sub-millisecond. For slower services set target to 10 percent of your p99 SLO.

## Putting it together: a decision checklist

Use this checklist when designing or reviewing a service's overload behaviour.

1. **Queue bound**: Is there a hard capacity limit? Calculate from max tolerated wait = bound / throughput.
2. **Rejection signal**: Does the producer get an immediate error or block with timeout? No silent drops.
3. **Priority shedding**: Are requests classified? Does high watermark shed low priority first?
4. **Concurrency limit**: Is there a max in-flight limit separate from queue bound?
5. **Control loop**: AIMD, gradient or CoDel? Choose one as primary. AIMD for CPU-bound. Gradient for mixed. CoDel for queue-delay SLO.
6. **Observability**: Export queue depth, sojourn time histogram, rejection rate, shed rate, current concurrency limit. Alert on rejection rate > 1 percent or sojourn p99 > target.
7. **Load test validation**: Run a step load test. Verify reported p99 matches actual p99 (no coordinated omission). Verify rejection triggers at bound. Verify concurrency limit drops before OOM.

## Worked example: sizing the bound

Service processes 2000 req/s at p50 2 ms. SLO: p99 < 100 ms. Max burst: 3x for 5 seconds.

Queue wait budget = 100 ms - 2 ms = 98 ms.
Bound = throughput * wait = 2000 * 0.098 = 196 requests. Round to 200.

Burst arrivals = 3 * 2000 * 5 = 30,000 requests.
Service capacity in 5 s = 2000 * 5 = 10,000 requests.
Excess = 20,000 requests.

With bound 200 the queue fills in 200 / (6000 - 2000) = 0.05 s. Rejection starts at 50 ms. 20,000 requests rejected. Client sees 429. Client backs off. Load drops. Queue drains in 200 / 2000 = 0.1 s. Total disruption 150 ms. No OOM. No cascade.

Without bound the queue absorbs 20,000 requests. Wait time = 20,000 / 2000 = 10 s. p99 = 10 s. Clients timeout. Retries add load. GC thrashes. OOM at 2 GB heap (20,000 * 100 KB). Service restarts. Downtime minutes.

The bound trades 20,000 rejected requests for 150 ms disruption. The trade is correct.

## Common mistakes

- **No bound because "memory is cheap"**. Memory is cheap until GC pauses hit 2 s and the health check fails.
- **Bound on thread pool not queue**. A fixed thread pool with unbounded queue still grows the queue. Bound the queue.
- **Rejection logged at DEBUG**. Rejection is a signal. Log at WARN. Alert on rate.
- **Single priority for all traffic**. The analytics ping that fills the queue and drops the payment is a career-limiting event.
- **AIMD only on error rate**. Error rate is late. Latency gradient or queue sojourn is early.
- **CoDel target copied from network defaults**. 5 ms target assumes sub-ms service. Set target to 0.1 * service_p99.

## What to ship this week

1. Add a bounded queue to your ingress handler. Start with capacity = peak_throughput * 0.1.
2. Export queue_depth, queue_sojourn_seconds histogram, rejection_total.
3. Add a 429 response with Retry-After: 1 on rejection.
4. Run a 10-minute ramp load test. Compare reported p99 vs actual p99 from client-side timestamps.
5. Pick one control loop. AIMD is simplest. Implement it. Watch the limit oscillate. Tune step and multiplier.

The queue is the shock absorber. Size it. Instrument it. Control it. Your p99 will stop lying.
