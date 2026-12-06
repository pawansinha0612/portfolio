---
title: Your Kafka lag metric is hiding the real queue length
date: 2026-12-14
summary: Offset lag alone misleads. Use Little's Law to convert lag to time lag, spot partition skew before rebalances, and tune max.poll.interval.ms so processing spikes don't trigger cascading rebalances.
description: Convert Kafka offset lag to time lag with Little's Law, detect partition skew, and prevent rebalance storms under load.
tags: Performance, Kafka, SRE
linkedin: |
  Offset lag of 5000 looks fine until throughput drops and time lag hits minutes. Little's Law: lag = throughput × time lag. If throughput halves, time lag doubles for the same offset number. Alert on time lag per partition, not total offset lag. Cap max.poll.records so no batch exceeds 30% of max.poll.interval.ms. What is the longest rebalance you have seen in production?
---
Your consumer group dashboard shows offset lag at 5000 messages. The team relaxes. Five minutes later the p99 latency of the downstream service hits 30 seconds and the on-call gets paged. Offset lag was low but time lag — the actual wait a message spends in the partition — was minutes because the consumer throughput had collapsed.

Offset lag is a queue length. Time lag is the queueing delay. They diverge when consumption rate drops. Little's Law (L = λW) connects them: lag (L) equals throughput (λ) multiplied by time lag (W). If λ halves, W doubles for the same L. A dashboard that only charts offset lag hides this.

## Offset lag vs time lag

Offset lag is `highWatermark - currentOffset` per partition. Sum across partitions for the group. Time lag is `offsetLag / consumptionRate`. Consumption rate is not constant. It drops when:

- GC pauses exceed `max.poll.interval.ms`
- Downstream database saturates
- A hot partition serialises work behind a single thread

Calculate time lag per partition. In Prometheus with the JMX exporter:

```promql
sum by (topic, partition) (kafka_consumergroup_lag) /
sum by (topic, partition) (rate(kafka_consumer_records_consumed_total[1m]))
```

The result is seconds. Alert on time lag > 30 s, not offset lag > 10000.

## Little's Law on the consumer group

Little's Law assumes a stable system. Kafka consumers violate stability during rebalances and when `max.poll.interval.ms` fires. Treat each partition as an M/G/1 queue. The service time distribution has a heavy tail from:

- Deserialization cost variance
- Downstream RPC latency variance
- Lock contention in the processing logic

When the 99th percentile service time approaches `max.poll.interval.ms`, the consumer leaves the group. The partition revokes, reassigns, and the new owner starts from the committed offset. Uncommitted work is reprocessed. Lag spikes.

Worked example. A partition receives 1000 msg/s. Average processing 5 ms/msg. Batch size 500. Poll interval 200 ms. `max.poll.interval.ms` = 300000 (5 min).

Steady state: λ = 1000, service time = 5 ms, utilisation ρ = λ × serviceTime = 5. That is impossible — the consumer cannot keep up. Real λ must be ≤ 200 msg/s for ρ < 1. If producers push 1000 msg/s, lag grows at 800 msg/s. After 60 s offset lag = 48000. Time lag = 48000 / 200 = 240 s. The dashboard shows 48000 offset lag. The time lag tells you the consumer is 4 minutes behind.

## Partition skew

Producers key by `userId`. Ten percent of users generate ninety percent of events. Those partitions accumulate lag while others sit idle. The consumer group has 12 partitions and 4 consumers. Each consumer owns 3 partitions. One consumer gets the three hot partitions. Its CPU saturates. Its poll loop slows. `max.poll.interval.ms` fires. Rebalance starts. All consumers stop. Lag on cold partitions jumps because they were not polled during the rebalance.

Detect skew with per-partition lag variance:

```promql
stddev by (topic) (kafka_consumergroup_lag) /
avg by (topic) (kafka_consumergroup_lag)
```

A coefficient of variation > 0.5 means skew is actionable. Fixes:

1. Increase partitions and consumers so hot partitions can be split (requires key change or sticky partitioner).
2. Use a custom partitioner that hashes a sub-key (userId + sessionId) to spread load.
3. Run a separate consumer group for the hot keys with dedicated resources.

## Rebalances under load

Eager rebalance (default before Kafka 2.4) revokes all partitions, then reassigns. Cooperative rebalance (incremental) revokes only moving partitions. Both pause consumption on affected partitions. During a rebalance the consumer does not poll. Lag on those partitions grows at producer rate.

If a rebalance takes 30 s and the hot partition receives 5000 msg/s, that partition accumulates 150000 messages of extra lag. The new owner must process the backlog before catching up. If processing rate is 2000 msg/s, catch-up takes 75 s. Total time lag added: 105 s.

Tune rebalance speed:

- `session.timeout.ms` = 45000 (detect dead consumer fast)
- `heartbeat.interval.ms` = 15000 (heartbeat every 1/3 session timeout)
- `max.poll.interval.ms` = 300000 (processing timeout)
- `rebalance.timeout.ms` = 60000 (cooperative rebalance deadline)

Set `max.poll.interval.ms` to at least 3 × p99 batch processing time. If p99 batch takes 40 s, set 120000. Do not set it to days; a stuck consumer would hold partitions hostage.

## max.poll.interval.ms and the death spiral

A consumer processes a batch. Downstream DB slows. Batch takes 310 s. `max.poll.interval.ms` = 300000. The consumer misses the heartbeat window. Coordinator marks it dead. Rebalance starts. Partitions revoked. Other consumers also miss heartbeats because they are processing large batches. The whole group rebalances repeatedly. Lag grows exponentially.

Break the spiral:

1. Cap batch size with `max.poll.records` so no single poll exceeds a known time budget.
2. Make processing async: hand off to a bounded executor, commit offsets only after completion, keep poll loop tight.
3. Set `max.poll.interval.ms` = 2 × (max expected batch time + GC pause budget).
4. Monitor `pollLatencyAvg` and `pollLatencyMax` from the consumer metrics. If `pollLatencyMax` > 0.5 × `max.poll.interval.ms`, reduce `max.poll.records` or add consumers.

## Checklist for production

- [ ] Alert on time lag per partition, not total offset lag
- [ ] Chart coefficient of variation of per-partition lag
- [ ] Set `max.poll.interval.ms` = 3 × p99 batch processing time
- [ ] Cap `max.poll.records` so worst-case batch < 0.3 × `max.poll.interval.ms`
- [ ] Use cooperative rebalance (Kafka ≥ 2.4) and `rebalance.timeout.ms` = 60000
- [ ] Run a synthetic consumer that produces and consumes a heartbeat topic; alert if end-to-end latency > 10 s
- [ ] Test rebalance behaviour with `kafka-consumer-groups.sh --bootstrap-server ... --group test --reset-offsets --to-latest --execute` in a staging cluster

## What to watch next

Offset lag is a vanity metric. Time lag is the SLI. Partition skew is the silent killer. Rebalances are the amplifier. Treat the consumer group as a queueing network, not a black box. Apply Little's Law per partition. Size `max.poll.interval.ms` to the tail of your processing distribution, not the average. And never assume the dashboard tells the truth until you have verified the consumption rate denominator.
