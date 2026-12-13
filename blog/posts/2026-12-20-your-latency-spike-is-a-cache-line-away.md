---
title: Your latency spike is a cache line away
date: 2026-12-20
summary: False sharing and NUMA effects silently add microseconds to tail latency. Learn to read perf counters, pad data structures, and pin threads so memory layout stops hurting performance.
description: Fix false sharing and NUMA latency with perf stat, cache-line padding, and thread pinning.
tags: Performance, Linux, Profiling, CPU
linkedin: |
  Your p99 latency jumped 7x after adding a simple per-thread counter. The code looks fine. The hardware disagrees.
  
  False sharing forces cache lines to ping-pong between cores. NUMA remote access adds 100ns per hop. Neither shows up in CPU utilisation.
  
  Run `perf stat -e cycles,instructions,cache-references,cache-misses,stalled-cycles-backend,cpu-migrations`. If IPC is under 1.0 or cache-miss rate exceeds 3 percent your data layout is the bottleneck.
  
  Pad each thread's hot data to 64 bytes. Pin threads to cores on one socket. Use `numactl --membind`. Watch p99 drop toward p95.
  
  What is the most surprising cache effect you have seen in production?
---
Your load test shows p99 latency at 2 ms. You add a counter per worker thread to track requests and the p99 jumps to 15 ms. The code change is trivial. The hardware cost is not.

Modern CPUs move data in 64-byte cache lines. When two threads on different cores write to variables that sit on the same line the hardware must bounce that line between L1 caches. This is false sharing. The cores are not sharing data logically but the cache coherence protocol treats them as if they are. Each write invalidates the line in the other core forcing a reload from L3 or main memory. The latency shows up as cycles stalled on memory not as CPU utilisation.

A second silent killer is NUMA. On a dual-socket server each socket has local memory. Accessing remote memory across the interconnect adds 80 to 120 nanoseconds per hop. If your allocator hands out pages from the wrong node or your threads migrate across sockets the tail latency grows without any change in application logic.

Both problems are invisible in high-level metrics. You need hardware counters to see them.

## Reading the right counters

Run `perf stat` on your workload for ten seconds. Focus on these fields.

```
perf stat -e cycles,instructions,cache-references,cache-misses,
  branch-misses,context-switches,cpu-migrations,stalled-cycles-frontend,
  stalled-cycles-backend -a -- sleep 10
```

**IPC** (instructions per cycle) is `instructions / cycles`. A healthy server workload on recent x86 runs at 1.5 to 2.5 IPC. Below 1.0 means the core is starving for data or waiting on memory.

**Cache miss rate** is `cache-misses / cache-references`. Above 5 percent in a hot path usually points to capacity misses or false sharing. Below 1 percent is typical for cache-friendly code.

**Stalled cycles backend** / `cycles` shows the fraction of cycles the pipeline could not retire instructions because of memory subsystem pressure. Above 30 percent warrants investigation.

**cpu-migrations** and **context-switches** rising under load suggest the scheduler is moving threads across sockets breaking NUMA locality.

## Detecting false sharing

False sharing inflates `cache-misses` without increasing `cache-references` proportionally because the line ping-pongs in L3. The signature is high `cache-misses` with low `LLC-load-misses` (last level cache) relative to `LLC-store-misses`.

Add the LLC detail counters:

```
perf stat -e LLC-loads,LLC-load-misses,LLC-stores,LLC-store-misses \
  -e cycles,instructions -a -- ./your_binary
```

If `LLC-store-misses` dominates the line is bouncing on writes. Map the hot addresses with `perf record -e mem:load,mem:store -a -- ./your_binary` then `perf report --stdio` to see which cache lines take the most misses.

## Fixing the data layout

The canonical fix is padding each thread's counter to a full cache line.

```c
// before: 8 bytes per thread, 8 threads share one line
uint64_t counters[8];

// after: 64 bytes per thread, each on its own line
struct aligned_counter {
    uint64_t value;
    char pad[56];
} counters[8];
```

In Go use `//go:align 64` on a struct field or embed a `[56]byte` pad. In Java annotate with `@Contended` (requires `-XX:-RestrictContended`). In Rust `#[repr(align(64))] struct Aligned(u64);`.

The trade-off is memory. Eight counters go from 64 bytes to 512 bytes. For thousands of threads the overhead matters. A middle ground is grouping counters by socket so threads on the same socket share a line but sockets do not. This reduces remote traffic while keeping the footprint smaller.

## Struct of arrays vs array of structs

When you iterate over a slice of structs the CPU fetches every field even if you only read one. Reorganise to struct of arrays so the hot field is contiguous.

```go
// array of structs: stride 40 bytes, only reading Status
// 1.6 cache lines per element
records := make([]Record, n)
for i := range records {
    _ = records[i].Status
}

// struct of arrays: stride 1 byte for Status
// 64 elements per cache line
statuses := make([]byte, n)
for i := range statuses {
    _ = statuses[i]
}
```

The second form can improve throughput by 2x to 4x when the working set exceeds L2.

## NUMA awareness

Check your topology first.

```
numactl --hardware
```

Typical output shows node distances. Local distance 10. Remote distance 20 or higher.

Bind the process to a node and allocate local memory.

```
numactl --cpunodebind=0 --membind=0 ./your_binary
```

For multi-threaded services run one process per socket with its own listener. Use `SO_REUSEPORT` so the kernel distributes connections across the processes. Each process stays on its node and touches only local memory.

If you must run a single process pin threads explicitly.

```go
runtime.LockOSThread()
// pin to logical CPU 0-15 on node 0
unix.SchedSetaffinity(0, cpuSet{0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15})
```

In Java use `-XX:ActiveProcessorCount` and container CPU quotas to limit the JVM to one socket. In C++ `pthread_setaffinity_np`.

## Verifying the fix

Re-run the same `perf stat` command. Expect:

- IPC up 20 to 40 percent
- `cache-misses` down 50 to 80 percent
- `stalled-cycles-backend` fraction halved
- `cpu-migrations` near zero

Run a latency histogram before and after. The p99 should drop toward the p95. If the tail stays long the bottleneck moved elsewhere — lock contention, GC pauses, or kernel lock contention. Use `perf record -g` to find the next hot spot.

## Checklist for the next deploy

- [ ] Run `perf stat` baseline on staging with production-like load
- [ ] Identify any `cache-misses` rate above 3 percent in hot paths
- [ ] Pad per-thread counters to 64 bytes
- [ ] Convert hot array-of-structs to struct-of-arrays
- [ ] Pin worker threads to cores on a single socket
- [ ] Use `numactl --membind` for the process
- [ ] Verify `cpu-migrations` stays at zero under load
- [ ] Compare p99 latency and IPC before and after

## When the hardware lies

Coordinated omission in your load generator can hide the true tail. If the generator waits for a response before sending the next request the measured latency excludes the queueing time during GC or cache storms. Use a constant-rate generator like `wrk2` or `k6` with `scenarios.executor: constant-arrival-rate` and capture the service time separately from the response time.

Also watch for safepoint bias in JVM profiles. The JIT only samples at safepoints so time spent in tight loops without allocation is invisible. Use `-XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints` or async-profiler with `--event cpu` to see the real on-CPU time.

Mechanical sympathy is not about micro-optimising every line. It is about knowing which lines the hardware cares about. The cache line is the quantum of data movement. The NUMA node is the quantum of memory latency. Align your data structures to those quanta and the tail latency takes care of itself.
