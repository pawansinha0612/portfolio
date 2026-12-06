---
title: Your load test lies: eBPF reveals scheduler and disk latency
date: 2026-12-15
summary: Use bpftrace and BCC tools like runqlat, biolatency, and tcpretrans to measure scheduler run-queue latency, block I/O latency, and TCP retransmissions without modifying application code.
description: Measure scheduler, disk, and network latency with eBPF tools runqlat, biolatency, tcpretrans.
tags: Performance, eBPF, Linux, Observability
linkedin: |
  Your load test says p99 is 1 ms. Production says 9 seconds. The code hasn't changed. The profiler shows nothing. The real culprit is kernel scheduler latency, disk queueing, or TCP retransmissions — all invisible to user-space tools. eBPF tools runqlat, biolatency, and tcpretrans expose them without code changes or restarts. Run the triad during your next load test and compare histograms. The bottleneck will show up in one of them. What kernel latency have you chased that turned out to be a scheduler stall?
---
Your load test reports a p99 latency of 1 ms. In production the same endpoint hits 9 seconds. The application code hasn't changed. The profiler shows no hot spots. The bottleneck is in the kernel scheduler and the storage subsystem, invisible to user-space tools.

## Why user-space profilers miss kernel latency

User-space profilers sample at safepoints or rely on timer interrupts that only fire when the thread is on-CPU. They cannot see time a thread spends waiting for a CPU (run-queue latency) or blocked on a disk request (block I/O latency). This blind spot is called coordinated omission: the measurement omits the very delays that dominate tail latency. eBPF runs in the kernel and hooks tracepoints, kprobes, and USDT probes, so it observes every scheduler decision and every block request completion.

## runqlat: scheduler run-queue latency

`runqlat` measures the time a task spends on the run queue before it actually executes. The metric is off-CPU time attributable to the Completely Fair Scheduler (CFS). CFS assigns each task a virtual runtime; when a CPU is oversubscribed, tasks queue and their virtual runtime drifts. The tool hooks `sched_wakeup` and `sched_switch` tracepoints, timestamps each wakeup, and emits a histogram of wait times.

Run it with bpftrace for a quick view:

```bash
bpftrace -e 'tracepoint:sched:sched_wakeup { @start[pid] = nsecs; } tracepoint:sched:sched_switch /@start[args->prev_pid]/ { @latency = hist(nsecs - @start[args->prev_pid]); delete(@start[args->prev_pid]); } END { print(@latency); }'
```

The BCC version `runqlat.py` adds per-CPU and per-PID breakdowns and can filter by cgroup. A typical output shows a histogram where the 99th percentile might be 15 ms while the median is 0.2 ms. That spread signals CPU saturation or CFS quota throttling. If you see a bimodal distribution, check for noisy neighbours sharing the same CPU set.

**Detection rule**: if `runqlat` p99 exceeds 10 ms on a latency-sensitive service, the scheduler is a contributor. Correlate with `mpstat -P ALL 1` and `cfs_quota_us` / `cfs_period_us` in the container cgroup.

## biolatency: block I/O latency

`biolatency` captures the time from block request issue (`block_rq_issue`) to completion (`block_rq_complete`). It reveals storage stack latency including driver, controller, and media. The tool builds a per-device histogram. Run the BCC script:

```bash
sudo /usr/share/bcc/tools/biolatency -D 60
```

The `-D` flag sets the duration in seconds. Output example:

```
device = nvme0n1
     usecs               : count     distribution
         0 -> 1          : 0        |                                        |
         2 -> 3          : 12       |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
         4 -> 7          : 45       |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@|
         8 -> 15         : 200      |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@| 
        16 -> 31         : 50       |@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@| 
        32 -> 63         : 5        |@@@@| 
        64 -> 127        : 1        |@| 
```

The arithmetic: total requests = 313. Weighted average ≈ (2*12 + 5.5*45 + 11.5*200 + 23.5*50 + 47.5*5 + 95.5*1) / 313 ≈ 13.2 µs. If the tail (64–127 µs) grows under load, the device queue depth or the NVMe controller is saturated. Compare with `iostat -x 1` `await` and `aqu-sz` fields. A rising `await` with flat `svctm` points to queueing, not device slowness.

**Trade-off**: `biolatency` adds negligible overhead (<1 µs per request) but cannot distinguish filesystem latency (page cache, journal) from raw device latency. Pair it with `ext4slower` or `xfsdist` for the filesystem layer.

## tcpretrans: TCP retransmissions

`tcpretrans` traces `tcp_retransmit_skb` kernel function to count and timestamp retransmitted segments. Retransmissions indicate packet loss, congestion, or middlebox interference. The BCC tool prints source, destination, port, and TCP state.

```bash
sudo /usr/share/bcc/tools/tcpretrans -p $(pgrep -f your-service)
```

Output columns: PID, COMM, IP, SADDR, DADDR, SPORT, DPORT, STATE, RETRANSMITS. A sudden spike in retransmits for a single flow often maps to a GC pause or a scheduler stall that empties the socket send buffer. Correlate with `runqlat` spikes at the same timestamps.

**Mechanism**: TCP uses an adaptive RTO (retransmission timeout) based on smoothed RTT and variance. When the sender's clock is stalled, the RTO timer expires late, causing a burst of retransmits once the thread resumes. This is a classic metastable failure pattern: a brief stall triggers congestion control backoff, which reduces throughput for seconds after the stall ends.

## Putting it together: a workflow

1. **Baseline**: run `runqlat`, `biolatency`, `tcpretrans` for 60 seconds during a steady load test. Save histograms.
2. **Stress**: increase concurrency until p99 latency degrades. Capture the same three traces.
3. **Compare**: overlay histograms. If `runqlat` tail grows first, the CPU is the bottleneck. If `biolatency` tail grows first, the storage path is the bottleneck. If `tcpretrans` spikes without CPU or disk change, inspect network path (MTU mismatch, conntrack table exhaustion).
4. **Validate fix**: apply a change (e.g., increase CPU quota, switch to `noop` scheduler, enable BBR). Re-run the 60-second baseline. The target metric should shift left.

## Checklist: when to reach for each tool

| Symptom | First tool | Confirm with | Typical fix |
|---|---|---|---|
| p99 latency spikes, CPU utilisation < 70% | `runqlat` | `mpstat`, cgroup `cpu.stat` | Raise CFS quota, isolate CPUs, tune `sched_latency_ns` |
| `iostat` await rises, `svctm` flat | `biolatency` | `blktrace`, `nvme-cli` | Increase queue depth, upgrade storage class, align I/O size |
| Throughput drops, no CPU/disk change | `tcpretrans` | `ss -ti`, `tcpretrans` per flow | Enable BBR, tune `tcp_rmem`/`tcp_wmem`, check middlebox |
| All three clean but latency high | `offcputime` (bpftrace) | `perf sched record` | Lock contention, page faults, GC safepoints |

Each tool adds less than 2% overhead on a 16-core box at 100k requests per second. They require root and a kernel with `CONFIG_BPF=y` and `CONFIG_BPF_SYSCALL=y` (standard on 5.10+). No application recompile, no restart. That is the eBPF advantage: you measure the system as it runs in production.

Next time your load test looks perfect but production burns, run the triad. The kernel already knows why. You just have to ask.
