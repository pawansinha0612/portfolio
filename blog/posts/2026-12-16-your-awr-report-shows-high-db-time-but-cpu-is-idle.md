---
title: Your AWR report shows high DB time but CPU is idle
date: 2026-12-16
summary: Decode the gap between DB time and DB CPU in Oracle AWR reports. Learn to read top wait events and SQL ordering to find the real bottleneck during load tests.
description: Read Oracle AWR reports for load testing: DB time vs CPU, wait events, SQL analysis.
tags: Performance, Oracle, Load Testing
linkedin: |
  Your AWR report says DB time is 45k seconds but DB CPU is only 8k. That 37k gap is wait time not work time. Stop tuning SQL and start reading the wait events.
  
  The top timed foreground event tells you the layer: log file sync means commit frequency, log file parallel write means storage latency, db file sequential read means index access paths, enq TX means application locking.
  
  Then cross reference SQL ordered by elapsed time (response time view) with SQL ordered by executions (throughput view). A query high on both lists is your lever. A query high only on executions may be chatty application code.
  
  One rule: use 15 minute snapshots for load tests. Hourly snapshots average away the peak you came to find.
  
  What wait event shows up most in your load test AWRs?
---
Your load test just finished. The AWR report shows DB time of 45,000 seconds over a 30 minute snapshot. DB CPU is only 8,000 seconds. The top timed foreground event is log file sync at 12,000 seconds. You are not sure whether to tune SQL, increase redo log size, or look at the storage layer.

DB time is the sum of all time spent by foreground sessions either on CPU or waiting for a non-idle event. DB CPU is the subset of that time where sessions were actively executing on a processor. The difference between them is wait time. When DB time far exceeds DB CPU the database is spending most of its life waiting not working. That gap is your first clue.

## DB time versus DB CPU

Look at the Load Profile section. DB Time per second tells you the average active sessions (AAS). If AAS is 25 on a 16 core machine you have more demand than CPU capacity even before you count waits. DB CPU per second shows how much of that demand is actual instruction execution. The ratio DB CPU / DB Time is your CPU utilisation efficiency. A ratio below 0.3 usually means the workload is wait bound.

In the example above DB time is 45,000 seconds. DB CPU is 8,000 seconds. Wait time is 37,000 seconds. The efficiency ratio is 0.18. That is a wait bound system. Do not start by tuning SQL execution plans. Start by finding what the sessions are waiting for.

## Top timed foreground events

The Top 10 Foreground Events by Total Wait Time table ranks wait events by total seconds waited. Each row shows waits, total wait time, average wait time, and percentage of DB time. Focus on the percentage of DB time column. Events that account for more than 10 percent of DB time are your primary targets.

Common patterns:

- log file sync high with low average wait time (1-3 ms) usually means commit frequency is high. Each commit forces a write to the redo log and a wait for the log writer to acknowledge. The fix is often batching commits or using asynchronous commit where durability requirements allow.
- log file parallel write high with high average wait time (10+ ms) points to storage latency on the redo log devices. Check write latency at the OS level with iostat or the storage array metrics.
- db file sequential read high suggests index heavy access paths or table access by rowid. Look at the SQL ordered by elapsed time to see which statements drive these reads.
- db file scattered read high indicates full table scans. Check if parallel query is configured and whether the scans are expected.
- enq: TX - row lock contention means application logic is serialising on the same rows. This is an application design issue not a database tuning issue.
- latch: cache buffers chains often appears with high concurrent access to hot blocks. Consider partitioning or reducing the hotspot.

Always check the average wait time. An event with 100,000 waits at 0.5 ms each is 50 seconds total. An event with 500 waits at 200 ms each is 100 seconds total. The second event hurts response time more even though it has fewer waits.

## SQL ordered by elapsed time versus executions

The SQL Statistics section has two orderings that answer different questions.

SQL ordered by elapsed time shows the statements that consumed the most wall clock time in the snapshot. This is the response time view. A single long running report query can top this list while contributing little to overall load.

SQL ordered by executions shows the most frequently executed statements. This is the throughput view. A simple primary key lookup executed 500,000 times may have low elapsed time per execution but high total CPU and latch pressure.

Compare the two lists. A statement that appears high on both lists is a high impact target. A statement high only on elapsed time may be a rare but expensive operation. A statement high only on executions may be a chatty application pattern.

Worked example. Suppose the top SQL by elapsed time is:

```
SQL ID: 7k3m2n1p9q8r4
Elapsed Time (s): 18,400
Executions: 120
Elapsed Time per Exec (s): 153.3
% DB Time: 40.9
```

And the top SQL by executions is:

```
SQL ID: a1b2c3d4e5f6
Elapsed Time (s): 3,200
Executions: 480,000
Elapsed Time per Exec (s): 0.0067
% DB Time: 7.1
```

The first query accounts for 40.9 percent of DB time but runs only 120 times. The second query runs 480,000 times but accounts for only 7.1 percent of DB time. If your goal is to reduce overall DB time the first query is the lever. If your goal is to reduce CPU consumption and latch contention the second query may be the lever because 480,000 executions generate significant parse and execute overhead even at 6.7 ms each.

Check the SQL ordered by CPU time as well. A statement with high CPU but low elapsed time is CPU bound. A statement with high elapsed time but low CPU is wait bound. The wait events for that SQL ID appear in the SQL Monitoring report or ASH.

## Putting it together a checklist

1. Calculate AAS from DB Time / snapshot duration in seconds. Compare to CPU core count.
2. Compute wait efficiency ratio DB CPU / DB Time. Below 0.3 is wait bound.
3. Identify the top wait event by percentage of DB time. Note its average wait time.
4. Map the top wait event to a layer: storage (log file parallel write, db file sequential read), commit behaviour (log file sync), concurrency (enq TX, latch), or configuration (log buffer, redo log size).
5. Pull the top 5 SQL by elapsed time and top 5 by executions. Find the intersection.
6. For each high impact SQL check its wait profile in ASH or SQL Monitoring. Does it wait on the same event as the instance level top event?
7. Verify the fix at the right layer. Storage latency needs storage team. Commit frequency needs application change. Hot blocks need schema or partitioning change.

## A note on snapshot duration

AWR snapshots default to 60 minutes. For load tests use 10 or 15 minute snapshots. A 60 minute snapshot averages away the peak behaviour you are trying to catch. If your load test runs for 30 minutes take two 15 minute snapshots and compare them. The peak snapshot will show the true contention.

## When the report lies

Coordinated omission in the workload generator can make the AWR report look healthier than reality. If the load driver pauses after each request to maintain a target rate the database sees idle time that masks queueing. The AWR report will show low DB time and low waits. The real system under uncoordinated load will queue and show high waits. Always run at least one uncoordinated burst test to validate the AWR picture.

The AWR report is a summary not a diagnosis. It tells you where the time went. You still need to trace the wait event to its root cause in the OS, storage, network or application layer. Use the report to narrow the search not to close the ticket.
