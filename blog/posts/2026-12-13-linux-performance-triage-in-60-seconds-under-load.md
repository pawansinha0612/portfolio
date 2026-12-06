---
title: Linux performance triage in 60 seconds under load
date: 2026-12-13
summary: Six standard tools show you CPU, memory, disk and network saturation in one minute. Here is what each column actually means when the system is hot.
description: Linux performance triage with uptime vmstat mpstat pidstat iostat free sar under load
tags: Performance, Linux, Observability
linkedin: |
  Your load test passes but p99 latency just jumped 100x. You have 60 seconds to find why.
  
  The kernel already counted the answer. Eight standard commands — uptime vmstat mpstat pidstat iostat free sar -n DEV/TCP — expose CPU scheduler memory disk and network saturation with zero overhead. The trick is knowing which column changes meaning under load. For example vmstat wa is not CPU wait it is storage saturation. iostat await vs svctm reveals queue depth via Little's Law. sar -n TCP retransmits per second directly maps to tail latency.
  
  Next time you hit a wall run the checklist in order. The bottleneck will be in the first tool that shows red.
  
  What is the first column you check when latency spikes?
---
Your load test hits the target throughput. The error rate is zero. Then the p99 latency jumps from 40 milliseconds to 4 seconds. You have one minute before the stakeholder asks why. You open an SSH session and need signal not noise.

The classic six-command checklist from Brendan Gregg's USE method gives you that signal. Each tool reads kernel counters so there is no instrumentation overhead. Run them in order and you see where the bottleneck lives across CPU scheduler memory disk and network. The columns below are the ones that change meaning under saturation.

## uptime — load average context

`uptime` prints three load averages over 1 5 and 15 minutes. Load average is the number of runnable plus uninterruptible tasks. A value above the CPU count means threads are queuing. The 1-minute figure reacts fast. The 15-minute figure shows sustained pressure. If the 1-minute average is double the CPU count and the 5-minute is still climbing the system is not catching up.

```
 10:15:23 up 14 days  3:42  2 users  load average: 48.2 31.7 18.4
```

On a 16-core box this says 48 threads want CPU. The run queue depth is roughly load minus cores so 32 tasks wait. That alone explains tail latency.

## vmstat — r b si so us sy wa st

Run `vmstat 1 5` for five one-second samples. The first line is since boot so ignore it. Watch these columns.

- **r** runnable tasks waiting for CPU. Same signal as load average but per second.
- **b** tasks in uninterruptible sleep usually waiting on disk I/O. A non-zero b means the block layer is saturated.
- **si** **so** swap in and out in kilobytes per second. Any sustained value means memory pressure. The OOM killer may fire soon.
- **us** **sy** user and system CPU percentage. High sy often means lock contention or excessive system calls.
- **wa** I/O wait. The CPU is idle but the run queue has tasks blocked on storage. This is not CPU saturation it is storage saturation.
- **st** steal time. The hypervisor did not give the vCPU its entitled cycles. Common on burstable instances or oversubscribed hosts.

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 24  3      0  1.2G  200M  12G    0    0   500  1200  8000 12000 15 10 60 15 0
```

Here r=24 on 16 cores means 8 tasks queued. b=3 shows three threads stuck on disk. wa=15 confirms storage is the limiter.

## mpstat — per CPU breakdown

`mpstat -P ALL 1` shows each logical CPU. Look for imbalance. One core at 100 %sy while others idle means a single-threaded lock or interrupt affinity problem. High **%irq** or **%soft** on one CPU means network receive processing is not spread across queues. Enable RPS or RSS or move IRQ affinity.

```
09:45:12     CPU    %usr   %nice    %sys %iowait    %irq   %soft  %steal  %guest  %gnice   %idle
09:45:13     all   12.5    0.0    8.2    15.3    0.5    1.2    0.0    0.0    0.0   62.3
09:45:13       0   10.1    0.0   45.6     0.2    2.1    5.4    0.0    0.0    0.0   36.6
09:45:13       1   13.2    0.0    5.1    20.4    0.1    0.3    0.0    0.0    0.0   60.9
```

CPU 0 spends 45 % in sys and 5 % in softirq. That is the network stack or a kernel lock. The other CPUs are fine. Fix by scaling receive queues or pinning the offending process.

## pidstat — per process truth

`pidstat -u -d -r -t 1` breaks down CPU disk and memory per thread. The `-t` flag shows threads. Sort by %CPU or kB_rd/s. A single thread at 100 %CPU on a multi-core box means the workload is not parallel. High **kB_wr/s** with low throughput means write amplification or fsync storms. **Minflt/s** and **majflt/s** show page faults. Major faults mean disk reads for memory pages.

```
UID       PID    %usr %system  %guest    %CPU   CPU  minflt/s  majflt/s     VSZ     RSS   %MEM  kB_rd/s kB_wr/s kB_ccwr/s  Command
1000    12345   45.2    2.1    0.0    47.3     3   1200      5        2.1G   1.8G   22.5   5000    20000     100  java
```

This JVM thread burns one core. The 20 MB/s write rate with modest throughput suggests synchronous logging or a checkpoint flush.

## iostat — device saturation

`iostat -xmt 1` gives extended stats in milliseconds. The columns that matter under load.

- **%util** device busy percentage. Near 100 means the device queue is full. On NVMe this can exceed 100 because of parallel queues.
- **await** average I/O completion time including queue time. If await is much larger than **svctm** the queue is deep.
- **aqu-sz** average queue length. Little's Law applies: throughput times latency equals queue depth.
- **r_await** **w_await** read and write latency split. Writes often stall on flush.

```
Device            r/s     w/s     rMB/s   wMB/s  rrqm/s  wrqm/s  %rrqm  %wrqm r_await w_await aqu-sz rareq-sz wareq-sz  svctm  %util
nvme0n1         5000   2000    200.0    80.0     0.0    100.0   0.0   5.0    0.5    12.0   25.0     40      40     0.1   95
```

%util 95 with w_await 12 ms and aqu-sz 25. The device handles 7000 IOPS but write latency is 24x the service time. The queue is the problem. Check for fsync barriers or RAID write penalty.

## free — available not free

`free -h` shows total used free shared buff/cache available. **Available** is the memory the kernel can reclaim without swap. It includes page cache and slab that can be dropped. **Free** is truly unused. If available drops below 10 % of total the page cache thrashes and major faults rise. Swap used greater than zero with available memory means the kernel swapped proactively. That is fine. Swap increasing under load means memory is exhausted.

```
              total        used        free      shared  buff/cache   available
Mem:           62Gi       45Gi       2.1Gi       500Mi       15Gi       14Gi
Swap:          4.0Gi       1.2Gi       2.8Gi
```

Available 14 GiB on 62 GiB is 22 %. Healthy. If available was 4 GiB the system would scan pages aggressively and latency would spike.

## sar -n DEV — network saturation

`sar -n DEV 1` shows interface counters. **rxpck/s** **txpck/s** **rxkB/s** **txkB/s** give throughput. **rxerr/s** **txerr/s** **coll/s** show errors. **rxdrop/s** **txdrop/s** mean the kernel ring buffer overflowed. Increase `net.core.netdev_max_backlog` or enable XDP.

```
09:50:01     IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s   rxcmp/s   txcmp/s  rxmcst/s   %ifutil
09:50:02     eth0    120000    115000   180000    175000      0.0      0.0      0.0      85.0
```

85 % interface utilisation on a 10 GbE NIC means 8.5 Gbps. Close to saturation. Packet drops will follow.

## sar -n TCP — retransmits and queue pressure

`sar -n TCP,ETCP 1` exposes TCP stack health. **retransmits/s** is the gold signal. Any sustained value means the network or the receiver is dropping packets. **tcpActiveOpens/s** **tcpPassiveOpens/s** show connection churn. High **tcpCurrEstab** with low throughput means idle connections consuming file descriptors. **tcpretrans/s** from ETCP breaks down fast retransmit vs timeout. Timeout retransmits mean RTO expiry which adds 200 ms to 3 seconds per event.

```
09:55:01    active/s passive/s    iseg/s    oseg/s  atmptf/s  estres/s  retrans/s  isegerr/s   orsts/s
09:55:02       500       450    120000   115000      10        5        200        0         2
```

200 retransmits per second on 120k segments in is 0.16 %. That is the tail latency source. Check switch buffers or receiver socket buffer sizing.

## Putting it together — a decision flow

1. **uptime** load > 2x cores → go to vmstat r and mpstat.
2. **vmstat** wa > 20 → go to iostat.
3. **vmstat** si so > 0 → go to free.
4. **vmstat** sy high → go to mpstat per CPU then pidstat -t.
5. **iostat** %util > 80 await > 10x svctm → storage bottleneck.
6. **sar -n DEV** %ifutil > 80 or rxdrop > 0 → network bottleneck.
7. **sar -n TCP** retrans > 1 % of segments → path or receiver problem.

Each step either isolates the layer or tells you the bottleneck moved. Fix the top signal then re-run the checklist. The bottleneck shifts. That is normal.

## 60-second checklist

- `uptime` — load average vs cores
- `vmstat 1 3` — r b si so us sy wa st
- `mpstat -P ALL 1 3` — per CPU sys irq soft steal
- `pidstat -u -d -r -t 1 3` — top offenders
- `iostat -xmt 1 3` — %util await aqu-sz r_await w_await
- `free -h` — available vs total swap trend
- `sar -n DEV 1 3` — %ifutil rxdrop txdrop
- `sar -n TCP,ETCP 1 3` — retransmits active passive

Run them in a tmux pane or a script. Capture the output. Compare before and after each change. The kernel does not lie. The counters do not need agents. They only need you to read the right columns.
