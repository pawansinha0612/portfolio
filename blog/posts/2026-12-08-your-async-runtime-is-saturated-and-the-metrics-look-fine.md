---
title: Your async runtime is saturated and the metrics look fine
date: 2026-12-08
summary: Event-loop lag in Node.js, blocking calls on async runtimes, and Java virtual thread pinning all hide behind healthy throughput numbers. Learn to detect saturation before it cascades.
description: Detect async runtime saturation: Node.js event-loop lag, blocking calls, Java virtual thread pinning.
tags: Performance, Node.js, Java, Concurrency
linkedin: |
  Your load test shows green CPU and healthy throughput. Then traffic spikes and p99 jumps from 45 ms to 12 seconds. The async runtime is saturated but standard metrics missed it.
  
  Node.js event-loop lag, Go scheduler latency, and Java virtual thread pinning all hide behind low utilisation numbers. The fix is not more cores. It is measuring the scheduler directly, offloading blocking work, and enforcing backpressure at the edge.
  
  One concrete takeaway: add `perf_hooks.monitorEventLoopDelay()` in Node, `/sched/latencies` in Go, or JFR `jdk.VirtualThreadPinned` in Java 21 to every load test. If scheduler latency p99 exceeds 10 ms you have a saturation problem no CPU chart will show.
  
  What saturation signal does your team watch today?
---
Your load test shows 95th percentile latency at 45 ms and CPU at 60 percent. The dashboard is green. Then a minor traffic spike hits and p99 jumps to 12 seconds while CPU barely moves. The thread pool is not exhausted. The database is not locked. The async runtime itself is saturated and none of your standard metrics caught it.

This pattern repeats across Node.js, Go, Java virtual threads and any runtime that multiplexes work onto a small number of carrier threads. The symptom is always the same: work arrives faster than the event loop or scheduler can dispatch it, but because the carriers are not blocked in the OS sense, utilisation metrics stay low. This article covers the three most common saturation modes, how to measure each one, and the fixes that actually move the needle.

## Node.js event-loop lag

Event-loop lag is the time between a callback being ready to run and the moment the event loop actually invokes it. In a healthy process this is sub-millisecond. Under saturation it grows linearly with queue depth. The mechanism is simple: the single-threaded event loop processes one microtask queue and one macrotask queue per tick. If any callback runs for 50 ms, every other ready callback waits at least 50 ms.

Node exposes this via `perf_hooks.monitorEventLoopDelay()`. The histogram it returns measures the delay in nanoseconds. A typical production check:

```js
const { monitorEventLoopDelay } = require('perf_hooks');
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => {
  const p99 = h.percentile(99);
  console.log({ eventLoopLagP99Ms: p99 / 1e6 });
  h.reset();
}, 10_000);
```

If p99 exceeds 10 ms you are already in the danger zone. At 50 ms the runtime cannot sustain 200 requests per second per core even if each request does almost no work. The fix is never to add more cores to a single process. The fix is to move CPU-bound work out of the event loop entirely. Use worker threads for crypto, image processing, heavy JSON parsing or any synchronous loop that exceeds 1 ms. Keep the event loop free for I/O orchestration only.

A common mistake is treating `setImmediate` or `process.nextTick` as a yield point that solves the problem. They only reorder work inside the same tick. The lag histogram will not improve. The only reliable pattern is offload.

## Blocking calls on async runtimes

Go, .NET, Rust async and Java virtual threads all share a failure mode: a blocking system call or library call parks a carrier thread. The runtime cannot schedule other tasks onto that carrier. If enough carriers park, the global run queue backs up and latency spikes. Throughput stays high because the parked threads are not counted as idle by the OS scheduler.

In Go the classic example is a CGO call or a DNS lookup that bypasses the net poller. In .NET it is `Task.Run` wrapping synchronous file I/O or a legacy ADO.NET call. In Rust it is a blocking `std::fs::read` inside an `async` function. The detection pattern is the same across runtimes: measure the scheduler queue depth or the time a task spends in the runnable state before execution.

Go exposes this via `runtime/metrics` with `/sched/goroutines:goroutines` and `/sched/latencies:latencies`. A p99 scheduler latency above 1 ms under load means carriers are parking. The fix is to wrap every blocking call in a dedicated thread pool (`runtime.LockOSThread` is not the answer) or use the runtime's async equivalent. For file I/O use `io_uring` on Linux 5.1+ or the platform async API. For legacy libraries run them in a separate process and communicate over a local socket.

Java virtual threads introduce a new variant of this problem called pinning.

## Java virtual thread pinning in JDK 21

A virtual thread is pinned when it cannot be unmounted from its carrier thread. While pinned, the carrier is unavailable for other virtual threads. Pinning happens in two cases: inside a `synchronized` block or method, and inside a native frame (JNI call). The JVM does not currently support asynchronous unmounting in these regions.

Pinning is not a bug. It is a correctness guarantee. The problem is that many libraries still use `synchronized` internally. A single pinned virtual thread blocks its carrier. If you run 10,000 virtual threads on 200 carriers and 50 of them hit a synchronized library method, you lose 25 percent of your scheduling capacity instantly.

Detection uses JFR. Enable the `jdk.VirtualThreadPinned` event:

```bash
java -XX:StartFlightRecording=name=pinning,settings=profile,
event=jdk.VirtualThreadPinned,duration=60s -jar app.jar
```

Then analyse with `jfr print --events jdk.VirtualThreadPinned recording.jfr`. Look at the `duration` field. A pinned event lasting 50 ms means the carrier was stuck for 50 ms. Multiply by the event count per second to get the fraction of carrier time lost.

Worked example: 200 carriers, 100 pinned events per second averaging 20 ms each. Total pinned time per second = 100 * 0.02 = 2 seconds. Carrier capacity per second = 200 seconds. Lost capacity = 2 / 200 = 1 percent. That is acceptable. If the same workload produces 2,000 pinned events per second at 20 ms, lost capacity = 40 / 200 = 20 percent. Latency will climb non-linearly because the remaining carriers absorb the queue.

The fix is to replace `synchronized` with `java.util.concurrent.locks.ReentrantLock` or `StampedLock` in your code. For third-party libraries you have three options: upgrade to a version that uses `Lock`, run the library call in a platform thread via `Executors.newThreadPerTaskExecutor(Thread.ofPlatform().factory())`, or accept the pinning and size your carrier pool larger using `-Djdk.virtualThreadScheduler.parallelism=400`. The last option is a band-aid. It increases memory footprint and does not solve the root cause.

Native frames are harder. If a JNI library blocks, the virtual thread pins for the entire JNI call. The only fix is to move that JNI call to a platform thread or rewrite the native code to be non-blocking.

## Cross-cutting detection checklist

Use this checklist in every load test before you declare a release ready.

| Runtime | Metric to watch | Threshold | Action if exceeded |
|---|---|---|---|
| Node.js | `perf_hooks` event-loop lag p99 | > 10 ms | Offload CPU work to worker threads |
| Go | `/sched/latencies` p99 | > 1 ms | Replace blocking calls with async equivalents |
| .NET | `ThreadPool.QueueLength` or `ThreadPool.GetAvailableThreads` | queue growing | Use `Task.Run` only for CPU work, never for blocking I/O |
| Java 21+ | JFR `jdk.VirtualThreadPinned` total pinned time per second | > 5 % of carrier capacity | Replace `synchronized` with `Lock`, isolate JNI calls |

Run each check for at least 5 minutes at 80 percent of target throughput. Short bursts hide saturation because the run queue drains during think time.

## Why standard metrics miss this

CPU utilisation measures time the OS scheduler spends running your threads. A parked carrier thread is not running but it is not idle either. It is in a wait state that the OS does not attribute to your process. Thread pool size metrics show configured maximum not active saturation. Queue depth metrics often measure the application queue not the runtime scheduler queue. The only reliable signal is the runtime's own scheduler latency or event-loop lag histogram.

Coordinated omission makes this worse. If your load generator pauses while waiting for a response, it stops sending new requests. The runtime queue drains. The next burst arrives into an empty queue and the lag histogram looks clean. Use a load generator that maintains constant arrival rate independent of response time. k6 with `open` model or `wrk2` with `--rate` does this correctly.

## The pattern that always works

Saturation in async runtimes is a queueing theory problem. Little's Law applies: average queue length = arrival rate * average wait time. When wait time grows, queue length grows. When queue length grows, memory pressure grows. When memory pressure grows, GC pauses grow. The cascade ends in a metastable failure where the system spends all its time managing queues instead of doing work.

The universal fix is backpressure at the edge. Reject or shed load before it enters the runtime queue. In Node.js use `http.Server.maxConnections` or a middleware that returns 503 when event-loop lag exceeds a threshold. In Go use a semaphore at the handler entry. In Java use a `Semaphore` or `Resilience4j` bulkhead around the virtual thread executor. The threshold is the lag value where p99 latency crosses your SLO. Measure that threshold in a staged load test, then hard-code it in production.

Async runtimes give you massive concurrency with low memory. They do not give you immunity from saturation. They only move the saturation point from thread exhaustion to scheduler latency. Measure the scheduler. Fix the blockers. Enforce backpressure. The dashboard will stay green for the right reasons.
