---
title: Fixed thresholds miss regressions in noisy CI runners
date: 2026-12-17
summary: CI runners add noise that hides real regressions and triggers false alarms. Compare distributions with change-point detection instead of chasing single-run thresholds.
description: Detect performance regressions in CI using distribution comparison and change-point detection, not brittle fixed thresholds.
tags: Performance, CI/CD, k6, Statistics
linkedin: |
  Your CI performance test passes. p99 is 180 ms against a 200 ms threshold. You merge. Production p99 hits 2 seconds.
  
  The runner shared a host with a noisy neighbour. Steal time spiked. The same commit runs 350 ms on a clean runner. A single threshold cannot see this.
  
  Fix: store full histograms, not percentiles. Compare PR runs to a baseline distribution using KS and Mann-Whitney tests. Track the main branch p99 series with CUSUM change-point detection. Signal on distribution shift, not threshold breach.
  
  One takeaway: 30 clean baseline runs give you a reference distribution. Every PR run adds a candidate histogram. A p-value < 0.01 on either test means the code changed the latency profile.
  
  What noise sources have bitten you in CI runners?
---
Your load test passes in CI with a p99 of 180 ms. The threshold is 200 ms. You merge. Production p99 hits 2 seconds two hours later. The CI runner shared a host with a noisy neighbour that stole CPU cycles during your test run. The next run on a clean host would have shown 350 ms. A single number hid the shift.

Fixed thresholds treat every run as a point estimate. They ignore variance. They ignore that CI runners are shared, burstable, and subject to thermal throttling, CPU steal time, and noisy neighbours. A threshold of 200 ms means nothing when the same commit produces 120 ms on a quiet runner and 280 ms on a busy one. You either set the threshold loose and miss regressions or tight and drown in false positives.

The fix is to stop comparing a run to a number and start comparing a run to a distribution. Collect enough runs to characterise the baseline distribution. Then use change-point detection to decide whether the new run comes from the same distribution or a shifted one.

## Why CI runners are noisy

A GitHub Actions ubuntu-latest runner runs on shared Azure hardware. You get a slice of vCPU that maps to a physical core with hyperthreading. The hypervisor schedules your vCPU alongside other tenants. When a neighbour spikes, your steal time rises. Linux reports this as `st` in `top` or `vmstat`. Your process waits. Request latency stretches.

Thermal throttling adds another layer. Sustained load raises package temperature. The firmware drops frequency. A 3 GHz core becomes 2.4 GHz halfway through a 5 minute test. The p99 drifts upward even though the code has not changed.

Network jitter matters too. The runner shares a NIC. Packet loss or queueing delay at the host level adds milliseconds to every HTTP call. You cannot control this. You can only measure it and account for it.

## Collect a baseline distribution

Run the same performance test on every merge to main for at least 30 runs. More is better. Store the full latency histogram for each run. Do not store only p50, p95, p99. Percentiles cannot be merged. If you only keep percentiles you lose the ability to recompute or to run a Kolmogorov-Smirnov test later.

Use k6 with the `json` output and the `--summary-export` flag. Extract the `http_req_duration` histogram buckets. k6 uses HdrHistogram under the hood. The buckets are logarithmic and mergeable. Save each run as a JSON file in an artefact store or a time-series database.

Example k6 script fragment:

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    baseline: {
      executor: 'constant-arrival-rate',
      rate: 200,
      timeUnit: '1s',
      duration: '5m',
      preAllocatedVUs: 50,
      maxVUs: 100,
    },
  },
  thresholds: {}, // no thresholds here
  summaryTrendStats: ['avg', 'min', 'med', 'max', 'p(90)', 'p(95)', 'p(99)', 'p(99.9)'],
};

export default function () {
  const res = http.get('https://api.example.com/health');
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(0.1);
}
```

Run this on every push to main. Upload the `summary.json` as a CI artefact. After 30 runs you have 30 histograms. Merge them into a single baseline histogram. This is your reference distribution.

## Compare distributions not points

When a pull request runs the test, you get a new histogram. Do not compare its p99 to a threshold. Compare the new histogram to the baseline histogram.

The two-sample Kolmogorov-Smirnov test (KS test) measures the maximum distance between two empirical cumulative distribution functions. The null hypothesis: both samples come from the same continuous distribution. A small p-value (say < 0.01) rejects the null. The alternative: the distributions differ in location, spread, or shape.

The Mann-Whitney U test (Wilcoxon rank-sum) tests whether a randomly chosen value from one distribution is likely greater than a randomly chosen value from the other. It is more sensitive to location shifts. Use both. KS catches shape changes. Mann-Whitney catches median shifts.

Python snippet using SciPy:

```python
import json
import numpy as np
from scipy import stats

def load_histogram(path):
    with open(path) as f:
        data = json.load(f)
    # k6 summary export stores values in 'metrics.http_req_duration.values'
    # but we need raw samples. Use the histogram buckets if raw not available.
    # For this example assume we saved raw samples array.
    return np.array(data['samples'])

baseline = load_histogram('baseline_histogram.json')
candidate = load_histogram('pr_123_histogram.json')

ks_stat, ks_p = stats.ks_2samp(baseline, candidate)
mw_stat, mw_p = stats.mannwhitneyu(candidate, baseline, alternative='greater')

print(f'KS statistic={ks_stat:.4f} p={ks_p:.4f}')
print(f'Mann-Whitney U={mw_stat:.0f} p={mw_p:.4f}')

alpha = 0.01
if ks_p < alpha or mw_p < alpha:
    print('REGRESSION DETECTED')
    exit(1)
else:
    print('NO REGRESSION')
    exit(0)
```

This works but it treats each PR as an independent test. It does not use the sequence of runs. Change-point detection uses the sequence.

## Change-point detection across runs

A change-point is a point in a time series where the statistical properties shift. In CI the time series is the sequence of p99 values (or better, the sequence of merged histograms) from successive main branch runs. You want to know: does the latest run belong to the current regime or has a new regime started?

Two practical algorithms:

1. **CUSUM (Cumulative Sum)** — tracks the cumulative sum of deviations from the baseline mean. When the sum crosses a threshold, a change is signalled. Fast to compute. Sensitive to sustained shifts. Needs a reference mean and variance from the baseline.

2. **Pettitt test** — non-parametric, based on Mann-Whitney. Finds the most likely change-point in a sequence. Gives a p-value for the existence of a change-point. No distribution assumption.

3. **Bayesian Online Change Point Detection (BOCPD)** — maintains a posterior over run length since last change. Updates with each new observation. Handles multiple change-points. More complex to implement.

For CI, CUSUM on the p99 series is a good start. Compute baseline mean `mu0` and standard deviation `sigma0` from the first 30 runs. For each new run `x_t` compute:

```
S_t = max(0, S_{t-1} + (x_t - mu0) - k * sigma0)
```

where `k` is a sensitivity parameter, typically 0.5 to 1.0. If `S_t > h * sigma0` signal a change. `h` is the decision threshold, typically 4 to 5.

Worked example. Baseline p99: mean 150 ms, sigma 15 ms. Set `k=0.5`, `h=5`.

Run 31: p99 = 155 ms. `S = max(0, 0 + (155-150) - 0.5*15) = max(0, 5 - 7.5) = 0`. No signal.
Run 32: p99 = 165 ms. `S = max(0, 0 + 15 - 7.5) = 7.5`.
Run 33: p99 = 170 ms. `S = max(0, 7.5 + 20 - 7.5) = 20`.
Run 34: p99 = 168 ms. `S = max(0, 20 + 18 - 7.5) = 30.5`.
Threshold `h*sigma = 5*15 = 75`. Not yet.
Run 35: p99 = 180 ms. `S = max(0, 30.5 + 30 - 7.5) = 53`.
Run 36: p99 = 185 ms. `S = max(0, 53 + 35 - 7.5) = 80.5`. Crosses 75. Signal at run 36.

The shift started around run 32. CUSUM detected it by run 36. A fixed threshold at 200 ms would have missed it entirely. A fixed threshold at 170 ms would have fired on run 33 (false positive if that run was just noise).

## Practical CI integration

GitHub Actions example. Store baseline in a repository-scoped artefact or an external store (S3, GCS, InfluxDB).

```yaml
name: Performance Regression
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  perf:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run k6
        run: k6 run --summary-export=summary.json script.js
      - name: Upload summary
        uses: actions/upload-artifact@v4
        with:
          name: k6-summary-${{ github.run_id }}
          path: summary.json
      - name: Detect regression
        if: github.event_name == 'pull_request'
        run: |
          python detect.py \
            --baseline s3://my-bucket/baseline_histogram.json \
            --candidate summary.json \
            --alpha 0.01
      - name: Update baseline
        if: github.event_name == 'push' && github.ref == 'refs/heads/main'
        run: |
          python update_baseline.py \
            --new summary.json \
            --baseline s3://my-bucket/baseline_histogram.json
```

The `detect.py` script runs the KS and Mann-Whitney tests. The `update_baseline.py` merges the new histogram into the baseline using HdrHistogram merge logic. This keeps the baseline current without manual intervention.

## Sample size and power

A single 5 minute run at 200 RPS produces 60,000 samples. That is plenty for a histogram. But the number of *runs* matters for the baseline. With 10 runs you cannot estimate the variance of the p99 reliably. With 30 runs you get a rough estimate. With 100 runs you can fit a distribution to the p99 series itself.

Power analysis: to detect a 10% shift in p99 with 80% power at alpha=0.01 using Mann-Whitney, you need about 25 runs per group if the coefficient of variation is 0.1. If CV is 0.2 you need 100 runs. CI noise often pushes CV to 0.15-0.25. Plan for at least 50 baseline runs before you trust the detection.

## What to do when a change is signalled

A signal is not a root cause. It says the distribution shifted. Next steps:

1. Re-run the same commit on a fresh runner. If the shift disappears, it was runner noise. Feed that run into the baseline and continue.
2. If the shift persists, bisect the commit range. Run the test on each merge commit between the last known good baseline and the current head. Binary search finds the offending commit in log2(N) runs.
3. Profile the offending commit. Use `perf`, `py-spy`, or your APM flame graphs. Look for new allocations, lock contention, extra SQL queries, or missing indexes.
4. Fix the code. Push the fix. The next main branch run should return to the baseline distribution. The CUSUM will reset as values return to `mu0`.

## Checklist for your CI pipeline

- [ ] Run performance test on every push to main
- [ ] Store full latency histogram per run (not just percentiles)
- [ ] Build baseline from at least 30 clean runs
- [ ] Compare PR runs to baseline using KS test and Mann-Whitney U test
- [ ] Run CUSUM on the main branch p99 time series
- [ ] Alert on change-point signal, not on threshold breach
- [ ] Automate baseline update after verified fixes
- [ ] Track runner steal time and CPU frequency as covariates

## Covariates explain the noise

Record `vmstat 1` output during the test. Parse `st` (steal time) and `cpu` frequency from `/proc/cpuinfo` or `turbostat`. Add these as features to a simple linear model:

```
p99 = beta0 + beta1 * steal_pct + beta2 * freq_ghz + epsilon
```

If `beta1` is significant, you can adjust the expected p99 for the observed steal time. This reduces false positives from noisy neighbours. It also tells you when the runner quality is too poor to trust. Set a steal time threshold (say 5%) above which you discard the run and re-queue.

## Summary

Fixed thresholds in CI are a category error. They compare a noisy point to a fixed line. The line does not move. The noise does. Distribution comparison asks whether the new run looks like the baseline runs. Change-point detection asks whether the sequence of runs has entered a new regime. Both answer the right question. Implement histogram collection, KS and Mann-Whitney tests, and a CUSUM monitor. You will catch regressions that thresholds miss and stop waking up for noise that thresholds flag.
