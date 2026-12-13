---
title: Your JMH benchmark is lying to you
date: 2026-12-21
summary: Warm-up, JIT tiers, dead-code elimination and constant folding silently corrupt microbenchmarks. Here is how to detect each one and what to change.
description: Fix JMH microbenchmarks corrupted by JIT tiers, dead-code elimination and constant folding.
tags: Performance, JMH, Java, Microbenchmarking
linkedin: |
  Your JMH benchmark says 0.3 ns/op. The method never executed. You measured an empty loop.
  
  The JIT legally deletes code whose results aren't used (dead code elimination) and folds constant inputs at compile time (constant folding). Warm-up iterations that are too short capture interpreter overhead mixed with C1/C2 transitions. A single fork hides bimodal distributions from different compilation decisions.
  
  One fix: every @Benchmark must return a value or call Blackhole.consume(). Use @Param for inputs, not static final constants. Run -f 5 -wi 10 -i 10 and verify fork-to-fork variation stays under 2%.
  
  What is the most subtle JMH lie you have caught?
---
Your microbenchmark reports 0.3 nanoseconds per operation. The profiler shows the method never runs. You just measured the overhead of an empty loop.

JMH (Java Microbenchmark Harness) is the standard tool for microbenchmarking on the JVM. It solves many problems but it cannot fix a benchmark that the optimiser has legally deleted. This post covers the four ways a benchmark lies to you and the exact JMH knobs to turn each one off.

## Warm-up and JIT tiers

The JVM starts in interpreted mode. After a method is called enough times it is compiled by the C1 client compiler. Later it may be recompiled by the C2 server compiler. This is tiered compilation. On-stack replacement (OSR) lets a running loop be swapped for a compiled version mid-execution. If you measure during these transitions you capture interpreter overhead mixed with compiled code.

JMH handles this with warmup iterations. The default is five warmup forks each with five iterations. That is often too little for C2 to kick in on larger methods. Increase warmup iterations until the score stabilises. Use `-wi 10 -i 10` on the command line or `@Warmup(iterations = 10) @Measurement(iterations = 10)` in code. Print compilation logs with `-XX:+PrintCompilation` to verify C2 compilation happened before measurement starts.

A common mistake is assuming one warmup phase is enough. The first fork runs cold. Subsequent forks reuse the same JVM but class loading and profile pollution differ. Run at least three forks (`-f 3`) and check that the scores converge. If fork one is 20 percent faster than fork three the JIT profile is still shifting.

## Dead code elimination

The JIT removes computations whose results are never used. This is dead code elimination (DCE). A benchmark that calculates a value and discards it will be optimised to a no-op. The measured time drops to the loop overhead.

```java
@Benchmark
public void wrong() {
    int sum = 0;
    for (int i = 0; i < 100; i++) {
        sum += i * i;
    }
    // sum is never used
}
```

The fix is to return the result or pass it to a consumer that the compiler cannot prove is a no-op. JMH provides `Blackhole` for this.

```java
@Benchmark
public void right(Blackhole bh) {
    int sum = 0;
    for (int i = 0; i < 100; i++) {
        sum += i * i;
    }
    bh.consume(sum);
}
```

`Blackhole.consume` is a native intrinsic that defeats DCE without adding measurable overhead. Do not write your own volatile field or `System.out.println`. Those add noise and can be optimised away in future JDKs.

## Constant folding

If the inputs to your benchmark are constants the JIT folds the entire computation into a constant at compile time. The benchmark then measures the cost of loading a constant.

```java
@Benchmark
public int folded() {
    return Math.sqrt(2.0 * 3.0); // becomes 2.449... at compile time
}
```

Use `@Param` to inject varying values at runtime. JMH generates a separate benchmark instance for each parameter value so the JIT sees different inputs.

```java
@State(Scope.Benchmark)
public static class Params {
    @Param({"10", "100", "1000"})
    public int size;
}

@Benchmark
public int notFolded(Params p, Blackhole bh) {
    int sum = 0;
    for (int i = 0; i < p.size; i++) {
        sum += i;
    }
    bh.consume(sum);
    return sum;
}
```

Constant folding also sneaks in through final fields and constant pool values. If a field is `static final` and initialised with a constant expression the JIT treats it as a constant. Mark it `volatile` or read it from a `State` object populated in `@Setup`.

## Forks and measurement stability

Each fork starts a new JVM. This isolates measurement from class loading, profile pollution and GC heuristics from previous runs. The default single fork is not enough for publication-grade numbers. Use `-f 5` for five forks. JMH reports the median and the confidence interval across forks.

Watch for bimodal distributions. If fork one and two cluster at 120 ns and fork three and four cluster at 180 ns the JIT made a different compilation decision. This happens when profile data from warmup leads to a different inlining choice. Increase warmup iterations or use `-XX:CompileThreshold` to force earlier compilation.

A practical rule: the coefficient of variation (standard deviation divided by mean) across forks should be under two percent. If it is higher, something is non-deterministic. Check for background GC, CPU frequency scaling, or other processes on the machine. Pin the benchmark to isolated cores with `taskset` or run in a dedicated container.

## A checklist you can use today

- Run with `-f 5 -wi 10 -i 10` as a baseline. Adjust up if scores drift.
- Every `@Benchmark` method must return a value or call `Blackhole.consume`.
- No `static final` constants used as inputs. Use `@Param` or `@Setup` populated fields.
- Print compilation logs once to verify C2 compilation before measurement.
- Check fork-to-fork variation. Investigate any run outside two percent of the median.
- Disable tiered compilation (`-XX:-TieredCompilation`) for a sanity run. If scores change dramatically your warmup was insufficient.
- Run on a quiet machine. Disable turbo boost and set governor to performance.

Microbenchmarking is not about the tool. It is about understanding what the optimiser is allowed to do and constraining the experiment so the measurement reflects the code you care about. The checklist above catches the four most common lies. Run it before you trust any number.
