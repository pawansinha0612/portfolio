---
title: Reading Postgres wait events when the database stalls
date: 2026-12-12
summary: Decode pg_stat_activity wait_event_type to distinguish lock contention from IO stalls and use pg_stat_statements to find the queries burning total time.
description: Decode Postgres wait events to find bottlenecks under load using pg_stat_activity and pg_stat_statements.
tags: Performance, PostgreSQL, Observability
linkedin: |
  Your Postgres load test passes but production times out. The dashboards show CPU at thirty percent. The application throws timeout errors. You check pg_stat_activity and see fifty sessions in wait_event_type Lock with wait_event tuple. You check pg_locks and find those sessions waiting on row exclusive locks held by other sessions. The root cause is a missing index on a high contention update path. pg_stat_statements confirms the update statement owns ninety percent of total_time. Add the index and the lock contention vanishes. Throughput doubles. The lesson is simple. Wait events tell you why the database cannot go faster. Read wait_event_type first. Drill into wait_event second. Use pg_stat_statements to attach the wait to a query. Fix the root cause. Measure again. What wait_event_type shows up most in your busiest clusters? #PostgreSQL #Performance #Observability
---
Your load test shows 5000 requests per second. The application logs show timeouts. pg_stat_activity shows dozens of sessions in wait_event_type Lock. You increase max_connections and the timeouts get worse.

This scenario is common. The database is not CPU bound. It is waiting. The wait_event_type column in pg_stat_activity tells you what the backend is waiting for. The wait_event column tells you the specific condition. Together they separate lock contention from IO stalls from client stalls. pg_stat_statements then shows which queries accumulate the most total time.

## Wait event types you will see

PostgreSQL classifies waits into a handful of types. Each type maps to a different subsystem.

Lock waits mean the heavyweight lock manager. A session holds a relation lock or a row lock and another session needs a conflicting mode. Common wait_event values: relation, extend, tuple, transactionid. These appear when long transactions hold rows or when DDL runs against busy tables.

LWLock waits protect shared memory structures. They spin for a short time then sleep. Common wait_event values: buffer_content, buffer_io, wal_write, lock_manager, procarray. High buffer_content contention often means hot pages in shared buffers. High wal_write means the WAL writer cannot keep up.

IO waits mean the backend asked the kernel for data and the kernel has not returned it yet. Common wait_event values: DataFileRead, DataFileWrite, WALWrite, WALSync, BufFileRead, BufFileWrite. These appear when the working set exceeds shared buffers or when the storage subsystem saturates.

Client waits mean the backend is ready but the client has not read the result or sent the next command. wait_event: ClientRead, ClientWrite. These are usually harmless but can mask application side latency.

Activity and Timeout types are rare in steady state. They appear during vacuum, checkpoint or idle in transaction.

## Query the live wait picture

Run this query while the load runs. It returns only active backends that are currently waiting.

```sql
SELECT pid,
       wait_event_type,
       wait_event,
       state,
       backend_type,
       query
FROM pg_stat_activity
WHERE state = 'active'
  AND wait_event_type IS NOT NULL
ORDER BY wait_event_type, wait_event;
```

Sample this every second for thirty seconds. Aggregate the counts per wait_event_type and wait_event. A simple awk script or a Grafana dashboard does the job. The distribution tells you where the time goes.

If Lock dominates, look at the wait_event. relation and extend point to DDL or autovacuum. tuple and transactionid point to long transactions or missing indexes. Check pg_locks for the blockers.

If LWLock dominates, buffer_content means many backends touch the same buffers. Consider partitioning the hot table or increasing shared_buffers. wal_write means the WAL flush rate cannot sustain the write volume. Check wal_buffers and wal_writer_delay. Consider synchronous_commit = off if durability allows.

If IO dominates, DataFileRead means the working set does not fit in shared buffers. DataFileWrite and WALWrite mean the storage write path is saturated. Check iostat await and util. Check cloud provider IOPS limits.

## Find the queries that burn total time

pg_stat_statements tracks every query that completes. The total_time column is the sum of execution time across all calls. It is the best signal for capacity planning.

```sql
SELECT query,
       calls,
       total_time,
       mean_time,
       rows,
       100.0 * total_time / sum(total_time) OVER () AS pct_total
FROM pg_stat_statements
ORDER BY total_time DESC
LIMIT 20;
```

The query above shows the top twenty statements by total time. The pct_total column shows each statement share of all database time. A single statement at forty percent is a clear target.

Mean time can hide outliers. A query that runs one hundred times at ten milliseconds and once at ten seconds has a mean of one hundred nine milliseconds. The ten second execution dominates total time but the mean looks modest. pg_stat_statements does not store percentiles. For that you need pg_stat_statements_ext or a sampling profiler like pg_sampling_profiler.

Reset the view after a schema change or a major version upgrade.

```sql
SELECT pg_stat_statements_reset();
```

## Coordinated omission in sampling

Sampling pg_stat_activity once per second misses waits shorter than the interval. This is coordinated omission. The measured distribution is biased toward longer waits. If you sample every second and a wait lasts five milliseconds you will never see it. The fix is to sample faster or to use a tool that records every wait event transition. pg_wait_sampling does this if you compile it in. For most teams a one second sample is good enough to see the dominant wait type. Just know that short frequent waits are under reported.

## Checklist for a stalled cluster

1. Capture pg_stat_activity wait_event_type distribution over a full load cycle.
2. Identify the top wait_event_type. Lock, LWLock or IO.
3. Drill into the specific wait_event for that type.
4. Query pg_locks for Lock waits. Query pg_stat_statements for the SQL behind the waits.
5. For LWLock buffer_content check shared_buffers hit ratio and hot pages.
6. For IO waits check iostat and cloud IOPS quotas.
7. Apply one change. Measure again. Repeat.

## A worked example

Say a test sends one hundred concurrent transactions. Each transaction updates a single row in a small table. The table has no index on the update column. pg_stat_activity shows fifty sessions in wait_event_type Lock wait_event tuple. pg_locks shows those sessions waiting for a row exclusive lock held by the other fifty sessions. pg_stat_statements shows the update statement at ninety percent total_time. The fix is an index on the update column. The lock contention disappears. Total throughput doubles.

The arithmetic: before index each transaction scans ten thousand rows. One hundred transactions scan one million rows. After index each transaction touches two pages. One hundred transactions touch two hundred pages. The page accesses drop from one million to two hundred.

## When the wait type lies

A session in wait_event_type ClientRead may actually be blocked on a lock held by another session that is in ClientRead. The waiter shows ClientRead because it has not yet reached the lock acquire code path. Always cross reference with pg_locks. If pg_locks shows granted false for the waiter pid the real wait is Lock.

Similarly a session in LWLock buffer_content may be waiting for an IO to complete on the same buffer. The buffer header shows IO in progress. The root cause is IO. Check the IO wait events on other sessions.

## Tooling beyond the basics

pg_stat_activity and pg_stat_statements are built in. For deeper analysis consider:

- pg_wait_sampling for wait event histograms without coordinated omission.
- pg_sampling_profiler for on CPU and off CPU profiles.
- pg_stat_kcache for kernel level CPU and IO accounting per query.
- pg_top or pg_activity for a live curses view.

Each adds overhead. Enable them only when you need the extra granularity.

## Summary

Wait events are the database telling you why it cannot go faster. Read wait_event_type first. Drill into wait_event second. Use pg_stat_statements to attach the wait to a query. Fix the root cause. Measure again. The loop is short and the payoff is large.
