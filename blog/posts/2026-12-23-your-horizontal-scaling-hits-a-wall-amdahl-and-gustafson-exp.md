---
title: Your horizontal scaling hits a wall — Amdahl and Gustafson explain why
date: 2026-12-23
summary: Amdahl's Law caps speed-up by the serial fraction. Gustafson's Law shows how problem growth changes the math. Here is how to read both for real systems.
description: Amdahl vs Gustafson laws for horizontal scaling limits and serial fraction impact
tags: Performance, Scaling, Architecture
linkedin: |
  Your service scales linearly to 32 cores. At 64 cores throughput flatlines. You have hit the serial fraction.
  
  Amdahl's Law gives the hard ceiling: max speed-up = 1/S. With 10% serial code you never exceed 10x no matter how many nodes you add.
  
  Gustafson's Law reframes it: if the problem grows with the hardware (more traffic, not faster single requests) scaled speed-up = S + (1-S)*N. Same 10% serial at 64 nodes gives 58x.
  
  The catch: in real systems the serial fraction S often grows with load. Lock contention rises. Leader elections slow. The bottleneck moves.
  
  Measure S at each load level. Fit the Amdahl curve. Watch where observed throughput diverges. That divergence is your next architectural target.
  
  What serial fraction surprised you most when you measured it?
---
Your load test shows linear scaling to 32 cores. You push to 64 and throughput barely moves. The CPU utilisation graph flattens while the run queue grows. You have hit the serial fraction.

Amdahl's Law and Gustafson's Law are the two mental models that explain this. Most engineers quote Amdahl and stop there. That is a mistake. The difference between them changes how you design for scale.

## Amdahl's Law: the hard ceiling

Amdahl's Law states that the maximum speed-up of a program with a fixed problem size is bounded by the serial fraction. The formula is:

```
Speed-up = 1 / (S + (1 - S) / N)
```

Where S is the serial fraction (0 to 1) and N is the number of processors. If 10 percent of your work cannot be parallelised (S = 0.1) the theoretical maximum speed-up is 10x no matter how many cores you throw at it. At N = 64 the speed-up is 1 / (0.1 + 0.9/64) ≈ 9.1x. At N = 256 it is 1 / (0.1 + 0.9/256) ≈ 9.9x. You are asymptotically stuck at 10x.

The serial fraction includes more than obvious locks. It includes:
- Global initialisation that runs once per process
- Contended data structures (a single queue, a central cache)
- Synchronous RPC chains where each hop waits for the previous
- Garbage collection stop-the-world pauses
- Database schema migrations that lock tables
- Leader election in consensus protocols

A common pattern is a request that acquires a distributed lock, calls three services sequentially, then releases the lock. Even if each service scales horizontally the lock and the chain are serial. The speed-up limit is set by that chain.

## Gustafson's Law: the problem grows

Gustafson observed that in practice we do not keep the problem size fixed. We use more cores to solve bigger problems in the same wall-clock time. His law reframes the equation:

```
Scaled Speed-up = S + (1 - S) * N
```

With the same S = 0.1 and N = 64 the scaled speed-up is 0.1 + 0.9 * 64 = 58.6x. The serial part stays constant in absolute time while the parallel part grows with N. This matches how real systems behave: you add shards to handle more traffic not to make a single request faster.

The catch is that Gustafson assumes the serial fraction stays constant as the problem grows. In many systems it does not. A global lock contention probability rises with throughput. A leader election takes longer as the cluster grows. A single writer database becomes a bottleneck at higher write volume. The serial fraction S becomes a function of load: S(load).

## Where the bottleneck moves

Fix the obvious serial section and the bottleneck moves. This is the universal scalability law in action (Gunther's USL). You optimise the lock. Throughput rises. Now the network serialisation path is the new serial fraction. You batch requests. Throughput rises. Now the garbage collector stop-the-world pause dominates. Each fix reveals the next serial fraction.

A typical case: a payment gateway processes 10k requests per second on 8 nodes. The profile shows 15 percent of CPU time in a global rate-limiter lock. You shard the rate limiter by customer ID. Throughput jumps to 40k on 32 nodes. Now the profile shows 20 percent in the database connection pool exhaustion. You increase the pool. Throughput hits 80k on 64 nodes. Now 25 percent is in the leader election of the consensus layer. The serial fraction did not shrink. It shifted.

## Measuring the serial fraction in production

You cannot rely on code inspection. Measure it.

1. Run a fixed-load test at increasing concurrency levels (N = 1, 2, 4, 8, 16, 32).
2. Record throughput X(N) at each level.
3. Compute observed speed-up: X(N) / X(1).
4. Fit Amdahl's model to find S. Use non-linear least squares on 1 / (S + (1-S)/N).
5. Plot observed vs predicted. The divergence at high N shows where Gustafson assumptions break.

A quick k6 script to gather the data:

```javascript
import http from 'k6/http';
import { sleep } from 'k6';

export const options = {
  scenarios: {
    scaling: {
      executor: 'per-vu-iterations',
      vus: 32,
      iterations: 1000,
      maxDuration: '10m',
    },
  },
};

export default function () {
  http.post('https://api.example.com/process', JSON.stringify({ id: __VU }));
  sleep(0.01);
}
```

Run this against a staging deployment with 1, 2, 4, 8, 16, 32 VUs. Extract the throughput from the summary. Fit the curve. If the fitted S is 0.08 but the observed speed-up at 32 VUs is only 12x instead of the predicted 11.5x you have a measurement error. If observed is 8x you have a hidden serial fraction that grows with load (coherency delay in USL terms).

## Decision rules for horizontal scaling

Use this checklist when a service claims to scale horizontally:

- [ ] Identify every global lock, single writer, leader election, and synchronous chain.
- [ ] Measure the serial fraction at current load using the method above.
- [ ] Project the Amdahl limit: max throughput = current_throughput / S.
- [ ] Ask: does the problem size grow with traffic (Gustafson) or stay fixed (Amdahl)?
- [ ] If Gustafson, verify S does not increase with load. Run the scaling test at 2x, 4x, 8x target load.
- [ ] If S grows, the system has a coherency bottleneck. Look for broadcast invalidations, distributed consensus, shared caches with high write ratios.
- [ ] Plan the next architectural change to attack the largest current serial fraction, not the one that was largest last quarter.

## When to stop adding nodes

Amdahl gives you a hard stop. Gustafson gives you a cost curve. The economic stop is where the marginal cost of a node exceeds the marginal revenue of the throughput it adds. That point is usually well before the Amdahl asymptote.

For a service with S = 0.05 the Amdahl limit is 20x. At N = 20 you get 13.3x. At N = 40 you get 16x. The last 20 nodes bought you only 2.7x more throughput. If each node costs $200/month and each 1x throughput is worth $500/month the 21st node loses money.

## The trap of "embarrassingly parallel"

Teams love to say their workload is embarrassingly parallel. Often it is not. A map-reduce job looks parallel until the reduce phase serialises on a single node. A sharded database looks parallel until a cross-shard transaction appears. A stateless API looks parallel until it calls a stateful downstream service.

The serial fraction is a system property not a code property. It includes the infrastructure, the deployment topology, the data model, and the consistency requirements. Changing any of those can shift S up or down.

## Summary

Amdahl's Law tells you the ceiling for a fixed workload. Gustafson's Law tells you the scaling potential if the workload grows with the hardware. Real systems live between them. The serial fraction is not a constant. It is a function of load, architecture, and data access patterns. Measure it. Track it. Attack the largest component. Then measure again because the bottleneck moved.

Your horizontal scaling wall is not a hardware limit. It is a serial fraction you have not found yet.
