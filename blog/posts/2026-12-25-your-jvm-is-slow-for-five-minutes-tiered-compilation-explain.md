---
title: Your JVM is slow for five minutes — tiered compilation explained
date: 2026-12-25
summary: Tiered compilation moves code through five levels before peak speed. Understand each tier, read PrintCompilation output, and spot deoptimisation when new classes invalidate inlining assumptions.
description: JVM tiered compilation levels 0-4, C1 vs C2, PrintCompilation reading, deoptimisation causes and fixes.
tags: Performance, JVM, JIT, Java
linkedin: |
  Your JVM runs 40x slower for the first five minutes because it's climbing five compilation tiers from interpreter to C2. Each tier trades compile speed for execution speed. The fix isn't "wait longer" — it's understanding where your code sits in that ladder. PrintCompilation shows you exactly which methods are stuck at tier 1 or getting deoptimised when a new class loads. What's the longest warmup you've had to explain to a product owner?
---
Your service starts and the first few thousand requests crawl at 200 ms latency. Five minutes later the same endpoint sits at 5 ms. The load test looks fine after warmup but the canary deploy just failed its SLA. You are watching tiered compilation in action.

The HotSpot JVM does not compile everything to optimised machine code at once. It walks through five compilation tiers trading compilation speed for execution speed. Each tier has a distinct role and skipping or misreading them leads to wrong conclusions about performance.

## The five tiers

Tier 0 is the interpreter. Bytecode executes directly with no compilation overhead. Profiling counters increment on every method entry and loop back edge. This tier exists so the VM can start instantly and gather runtime data.

Tier 1 is C1 with no profiling. The client compiler (C1) produces quick machine code using a simple template based code generator. It does not embed profile data. Compilation is fast but the generated code is generic.

Tier 2 is C1 with limited profiling. The same C1 compiler adds invocation counters and branch profiling. This lets the VM identify hot paths without the cost of full profiling.

Tier 3 is C1 with full profiling. All profiling hooks are active. The compiled code records type profiles at call sites and loop iteration counts. This data feeds the server compiler later.

Tier 4 is C2. The server compiler uses the full profile data to generate highly optimised code. It performs aggressive inlining, escape analysis, loop unrolling and vectorisation. Compilation takes longer but the resulting code runs at peak throughput.

A typical method climbs 0 → 1 → 2 → 3 → 4 as its invocation count crosses thresholds. The thresholds are tunable via `-XX:Tier3InvocationThreshold`, `-XX:Tier4InvocationThreshold` and related flags.

## C1 versus C2

C1 optimises for compilation latency. It uses a linear scan register allocator and a simple SSA form. It inlines based on static heuristics and profile data but avoids expensive global optimisations. C1 code is typically 20 to 30 percent slower than C2 at steady state.

C2 optimises for peak throughput. It builds a full control flow graph, runs global value numbering, performs loop transformations and uses a graph colouring register allocator. It speculatively inlines virtual calls based on type profiles and guards them with uncommon traps.

The trade off is compilation time. C2 can take ten to fifty times longer to compile a method than C1. On a large codebase the compiler threads can consume significant CPU during warmup. If you see `CompileQueue` backing up in `jcmd <pid> Compiler.queue` you are compilation bound.

## Reading PrintCompilation output

Enable `-XX:+PrintCompilation -XX:+PrintCompilationDetails` to see the tier journey. Each line shows the compilation id, tier, method name, size and status.

```
  123  1       3  java.lang.String::hashCode (55 bytes)
  124  3       3  java.util.HashMap::get (112 bytes)
  125  4       4  com.example.PaymentService::process (210 bytes)
  126  4  made not entrant  com.example.PaymentService::process (210 bytes)
```

The third column is the tier. A line ending with `made not entrant` means the nmethod was invalidated. The next compilation for that method will likely be at a higher tier or a recompilation after deoptimisation.

Watch for `made zombie` which indicates the code is no longer reachable and will be swept. Frequent `made not entrant` on the same method signals deoptimisation storms.

## Deoptimisation when a new class breaks inlining

C2 speculatively inlines virtual calls based on the observed receiver types. If a new class is loaded that implements the same interface and becomes a receiver at that call site the assumption breaks. The VM triggers an uncommon trap, deoptimises the frame and recompiles.

Imagine a payment processor that inlines `PaymentGateway::charge` because only `StripeGateway` has been seen. A feature flag enables `AdyenGateway` at runtime. The next call through that site hits the uncommon trap. The thread falls back to tier 3 or the interpreter while C2 recompiles with a megamorphic guard or a new inline cache.

This deoptimisation is visible in `-XX:+PrintSafepointStatistics -XX:PrintSafepointStatisticsCount=1` as `deopt` events. Correlate with class loading logs `-Xlog:class+load=info` to confirm the trigger.

The cost is not just the trap. The thread must reconstruct interpreter state from the compiled frame. This involves walking the stack map and materialising local variables. For deep inlining chains the overhead can be milliseconds per event.

## Mitigation strategies

Pin critical paths to C1 with `-XX:CompileCommand=dontinline,com.example.Critical::path` if warmup latency matters more than peak throughput. Use `-XX:TieredStopAtLevel=1` to disable C2 entirely for short lived batch jobs.

For services that must hit SLA from request one, consider AppCDS (Application Class Data Sharing) to reduce interpreter time and AOT compilation via GraalVM native image or `-XX:AOTMode=compile` on supported JDKs.

Profile guided optimisation with `-XX:+ProfileGuidedOptimization` on JDK 21 plus lets you feed production profiles into the build so C2 starts with accurate type data.

## Checklist for warmup investigations

- Capture `PrintCompilation` for the first ten minutes
- Count `made not entrant` per method
- Correlate deoptimisation spikes with class load events
- Check compiler thread CPU with `top -H -p <pid>`
- Verify `TieredStopAtLevel` matches your latency target
- Measure time to first C2 compilation for your hottest endpoints

The JVM is not slow. It is investing compilation budget to buy throughput later. Your job is to decide whether that trade off fits your SLA and to prove it with data not guesses.
