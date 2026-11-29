---
title: Your container OOMed but metrics show 60% usage
date: 2026-12-06
summary: container_memory_usage_bytes includes page cache, hiding real memory pressure. Use working_set_bytes and JVM Native Memory Tracking to see what the OOM killer sees.
description: Why container_memory_usage_bytes misleads, working_set_bytes explained, JVM heap vs native memory.
tags: Performance, Kubernetes, JVM, Observability
linkedin: |
  Your container shows 60% memory usage. The OOM killer disagrees.
  
  `container_memory_usage_bytes` includes page cache. The OOM killer counts `memory.current` — anonymous pages plus active file pages. Inactive file pages (page cache) are free real estate.
  
  A JVM with 2 GiB heap on a 4 GiB limit often uses 3.5 GiB native: metaspace, code cache, 300 thread stacks, direct buffers, GC structures. Page cache on top makes `usage_bytes` look high while `working_set_bytes` stays near the danger zone.
  
  Fix: alert on `working_set_bytes / limit > 0.8`, scrape `memory.current` from cgroup v2, enable `-XX:NativeMemoryTracking=summary` in prod.
  
  What's the highest native memory overhead you've seen outside the heap?
---
Your load test runs for two hours. Every dashboard shows container memory at 60% of the 4 GiB limit. You ship to production. Three hours later the pod is OOMKilled. The metrics still say 60%. What happened?

The metric you trusted — `container_memory_usage_bytes` from cAdvisor or kube-state-metrics — includes page cache. The OOM killer does not care about page cache. It counts memory charged to the cgroup: anonymous pages (heap, stacks, direct buffers, JIT code, mmapped files without MAP_SHARED) plus active file-backed pages. Inactive file pages (page cache) are reclaimable. When the kernel needs memory it drops them first. Your container can sit at 90% `usage_bytes` with 80% page cache and be perfectly safe. Or it can sit at 60% `usage_bytes` with almost zero page cache and be one allocation away from death.

## The three numbers you need

| Metric | Source | What it includes | OOM relevance |
|--------|--------|------------------|---------------|
| `container_memory_usage_bytes` | cAdvisor / kube-state-metrics | RSS + page cache (active_file + inactive_file) + kernel stacks + slab | Misleading |
| `container_memory_working_set_bytes` | cAdvisor / kube-state-metrics | usage_bytes - inactive_file (approx) | Close to OOM view |
| `memory.current` / `memory.max` | cgroup v2 fs (`/sys/fs/cgroup/memory.current`) | Exact charge the kernel uses for OOM | Ground truth |

`working_set_bytes` is a heuristic: `usage_bytes - inactive_file`. It assumes inactive file pages are clean and reclaimable. That assumption holds for most workloads but breaks when you mmap large read-only files (JARs, model weights) and touch them — those pages become active_file and stay charged. The cgroup v2 `memory.current` is the authoritative number. Read it directly from the container:

```bash
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
```

If you are on cgroup v1 the files are `memory.usage_in_bytes` and `memory.limit_in_bytes`. The values are in bytes. Divide by 1024^3 for GiB.

## Why the JVM makes this worse

A JVM with `-Xmx2g` on a 4 GiB limit does not use 2 GiB. It uses:

- Heap: 2 GiB (your `-Xmx`)
- Metaspace: class metadata, default max unlimited, capped by `MaxMetaspaceSize` or container limit
- Code cache: JIT compiled code, default 240 MiB, tuned via `ReservedCodeCacheSize`
- Thread stacks: `-Xss` × thread count (default 1 MiB per thread on Linux x64)
- Direct buffers: `ByteBuffer.allocateDirect`, Netty, gRPC, off-heap caches
- JNI / native libraries: any `malloc` from native code
- GC structures: card tables, remembered sets, thread-local allocation buffers
- Symbol tables, string tables, arena allocations

All of the above is **native memory** — anonymous pages charged to the cgroup. None of it shows in heap dumps. A typical Spring Boot service with 200 threads, gRPC, and a 2 GiB heap often consumes 3.2–3.6 GiB total RSS. At 4 GiB limit you have 400–800 MiB headroom. Page cache on top pushes `usage_bytes` higher while `working_set_bytes` stays near the real pressure.

## Native Memory Tracking (NMT)

Enable NMT at startup:

```bash
-XX:NativeMemoryTracking=detail -XX:+UnlockDiagnosticVMOptions
```

`detail` has ~5-10% overhead. `summary` is lighter but hides per-thread stacks. Dump it from inside the container:

```bash
jcmd <pid> VM.native_memory summary
jcmd <pid> VM.native_memory detail > nmt.txt
```

The output breaks native memory into categories: Heap, Class, Thread, Code, GC, Compiler, Internal, Other, Symbol, Native Memory Tracking, Arena Chunk, Tracing, Logging, Arguments, Module, Synchronizer, Safepoint. Add the `committed` column. That total should match `memory.current` minus page cache. If it does not, you have untracked native allocations (JNI, `mmap` without `MAP_ANONYMOUS`, container runtime overhead).

## Detecting the squeeze before OOM

1. **Alert on `working_set_bytes / memory.max > 0.8`** not `usage_bytes`.
2. **Track `memory.current` directly** via node exporter `container_memory_working_set_bytes` or a custom collector reading cgroup fs.
3. **Correlate with `container_memory_failcnt`** (cgroup v1) or `memory.events` `oom_kill` (cgroup v2). A non-zero counter means the OOM killer already visited.
4. **Watch `pgmajfault` rate** in `cgroup.stat` or `memory.stat`. Rising major faults mean the kernel is reclaiming page cache aggressively — your working set exceeds available memory.
5. **Run NMT weekly** in staging under load. Compare `committed` totals across releases. A 200 MiB jump in `Thread` or `Internal` is a leak.

## Checklist for every deploy

- [ ] Limit ≥ `-Xmx` + `MaxMetaspaceSize` + `ReservedCodeCacheSize` + (`-Xss` × max threads) + 500 MiB direct buffer headroom + 200 MiB GC overhead
- [ ] `working_set_bytes` alert at 80% of limit
- [ ] `memory.current` scraped and graphed per pod
- [ ] NMT `detail` enabled in staging, `summary` in production
- [ ] `oom_kill` counter alerted (any > 0 pages)
- [ ] Major fault rate alerted (sustained > 50/s per core)

## A worked example

Say a pod has:
- Limit: 4 GiB = 4,294,967,296 bytes
- Heap: `-Xmx2g` = 2,147,483,648 bytes
- Metaspace: `MaxMetaspaceSize=512m` = 536,870,912 bytes
- Code cache: `ReservedCodeCacheSize=240m` = 251,658,240 bytes
- Threads: 300 × 1 MiB = 314,572,800 bytes
- Direct buffers: estimated 300 MiB = 314,572,800 bytes
- GC/other: ~200 MiB = 209,715,200 bytes

Total committed native ≈ 3,774,873,600 bytes ≈ 3.52 GiB.

Headroom = 4 - 3.52 = 0.48 GiB = 480 MiB.

If the node is under memory pressure and the container has 500 MiB of inactive page cache, `usage_bytes` = 3.52 + 0.5 = 4.02 GiB → 93% of limit. `working_set_bytes` ≈ 3.52 GiB → 88%. The pod is not OOMing yet but it has no margin. A traffic spike adding 100 threads (100 MiB stacks) + 100 MiB direct buffers pushes committed to 3.72 GiB. The kernel reclaims the 500 MiB page cache. `usage_bytes` drops to 3.72 GiB (87%). `working_set_bytes` rises to 3.72 GiB (87%). Still alive. Another spike: 50 more threads, 50 MiB buffers → 3.82 GiB committed. Kernel has nothing left to reclaim. Next allocation triggers OOM. `usage_bytes` never exceeded 90%. `working_set_bytes` told the truth.

## Fixing the limit

Do not guess. Measure `memory.current` under sustained production load for 24 hours. Take p99 of that series. Add 15% margin. Set `memory.max` to that value. If the number exceeds what the node can give, you have three choices:

1. Reduce heap (`-Xmx`) — but watch GC pause percentiles.
2. Reduce thread count — move to virtual threads (JDK 21+) or reactive.
3. Offload — move caches to Redis, move model weights to shared volume with `emptyDir` medium=Memory (still charged to pod) or separate sidecar.

The OOM killer is deterministic. It compares `memory.current` to `memory.max`. Your dashboards should show the same comparison. Stop trusting `usage_bytes`.
