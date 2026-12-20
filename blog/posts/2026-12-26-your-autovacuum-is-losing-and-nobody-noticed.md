---
title: Your autovacuum is losing and nobody noticed
date: 2026-12-26
summary: Autovacuum defaults trigger too late on large tables. Learn to read n_dead_tup, tune per-table scale factors, and avoid cost throttling before bloat kills p99.
description: PostgreSQL autovacuum: n_dead_tup, scale factor, cost limit and per-table tuning for big tables
tags: PostgreSQL, Performance, Autovacuum
linkedin: |
  Your p99 latency just jumped from 40 ms to 4 seconds, but CPU is flat and no query changed.
  
  The likely suspect is autovacuum falling behind on a large table. PostgreSQL starts a vacuum only when dead tuples exceed reltuples times autovacuum_vacuum_scale_factor plus autovacuum_vacuum_threshold. With the default 0.2 scale factor on a 600 million row table, that trigger is 120 million dead tuples. If your workload creates 800,000 dead tuples per hour, vacuum does not start for about six days. Meanwhile bloat grows and index scans slow down.
  
  Fix it by lowering the scale factor on that table to 0.01 or 0.005, then watch n_dead_tup in pg_stat_user_tables.
  
  What autovacuum scale factor do you set on your biggest tables?
  
  #PostgreSQL #Performance #Autovacuum
---
Your monitoring shows CPU at 30 percent and no slow queries. Then p99 latency on the orders table jumps from 40 ms to 4 seconds. You check the application logs and nothing changed. The table has 600 million rows and autovacuum has not run on it for three days.

PostgreSQL uses MVCC, which keeps multiple versions of a row so concurrent transactions can read a consistent snapshot. Every update or delete leaves the old row version behind until vacuum removes it. Those dead row versions are tracked as n_dead_tup in pg_stat_user_tables. Autovacuum is supposed to start when n_dead_tup crosses a threshold, but the default threshold is proportional to table size. On big tables that proportional trigger is too late.

## The default scale factor is a trap on big tables

The global setting autovacuum_vacuum_scale_factor defaults to 0.2. Autovacuum starts a table vacuum when:

dead tuples > reltuples * autovacuum_vacuum_scale_factor + autovacuum_vacuum_threshold

The default threshold is 50 tuples. Say a table holds 600 million rows. The trigger is 600,000,000 * 0.2 + 50, which equals 120,000,050 dead tuples. If your application creates 800,000 dead tuples per hour through updates and deletes, autovacuum does not start for 120,000,050 divided by 800,000, about 150 hours. That is just over six days of bloat before the first vacuum even begins.

During those six days, indexes still point to dead tuples. Heap fetches skip over more and more dead space. The p99 latency you saw is the cost of scanning through bloat, not a query regression.

## n_dead_tup is your early warning

You can see this coming in pg_stat_user_tables before users notice. Run this query:

```sql
SELECT
  schemaname,
  relname,
  n_dead_tup,
  n_live_tup,
  last_autovacuum,
  last_vacuum,
  autovacuum_count,
  vacuum_count
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
ORDER BY n_dead_tup DESC;
```

Compare n_dead_tup against the calculated trigger for each table. If n_dead_tup is climbing and last_autovacuum is NULL or days old, autovacuum is losing. A table with 600 million live rows and 100 million dead tuples is not vacuuming under the defaults, even though it is carrying 14 percent dead rows.

Bloat is dead tuples and unused space that remain in table files because vacuum has not removed them.

## Cost throttling makes it worse

Even when autovacuum runs, it is throttled by cost. Autovacuum charges a cost for each page and tuple it touches. When the accumulated cost reaches autovacuum_vacuum_cost_limit, the worker sleeps for autovacuum_vacuum_cost_delay before continuing. The default cost limit is 200 and the default delay is 20 milliseconds. This is intentional throttling: the vacuum slows down so it does not starve user transactions, but on a busy system the worker spends more time sleeping than cleaning.

The result is a vacuum that starts late and runs slowly. It can never catch up with a high-write table. Fixing the scale factor helps it start sooner. Fixing the cost limit helps it finish sooner.

## Fix the table, not just the cluster

You can override the scale factor and threshold per table with ALTER TABLE. This lets you optimise vacuum frequency for your biggest tables without changing the defaults for everything else. For the orders table:

```sql
ALTER TABLE orders SET (
  autovacuum_vacuum_scale_factor = 0.01,
  autovacuum_vacuum_threshold = 1000
);
```

The new trigger is 600,000,000 * 0.01 + 1000, which equals 6,001,000 dead tuples. At 800,000 dead tuples per hour, vacuum starts after about 7.5 hours instead of six days.

Raising autovacuum_vacuum_cost_limit globally lets each worker do more work before it sleeps. Moving it from 200 to 1000 means roughly five times the work per burst, at the cost of more I/O and CPU competition with user queries. Set autovacuum_vacuum_cost_delay to 0 only if you can spare the I/O and your storage can absorb it.

Do not reach for VACUUM FULL as the first fix. VACUUM FULL rewrites the whole table and holds an exclusive lock, so reads and writes block until it finishes. It also needs free disk space roughly equal to the table size. Use it only when you must reclaim disk and can schedule the lock.

## Checklist: prove it before you tune it

- Query pg_stat_user_tables for n_dead_tup, n_live_tup and last_autovacuum on your largest tables.
- Calculate the trigger: reltuples * autovacuum_vacuum_scale_factor + autovacuum_vacuum_threshold.
- If n_dead_tup is within 20 percent of the trigger and last_autovacuum is stale, lower the scale factor on that table.
- Monitor n_dead_tup after the change. It should stay well below the trigger and last_autovacuum should update regularly.
- Watch disk I/O and CPU after raising cost limits. More aggressive vacuum trades bloat for contention.

Autovacuum is a background process, not a safety net. On big tables the defaults assume your problem is small. Change the assumption before the latency does.
