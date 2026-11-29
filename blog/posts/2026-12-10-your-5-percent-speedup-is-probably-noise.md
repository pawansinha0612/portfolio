---
title: Your 5 percent speedup is probably noise
date: 2026-12-10
summary: Run-to-run variance swallows small gains. Use confidence intervals, Mann-Whitney U and A/A tests to prove a change is real before you ship it.
description: Statistically sound performance comparisons: confidence intervals, Mann-Whitney U, A/A tests, detecting real speedups.
tags: Performance, Statistics, k6, Benchmarking
linkedin: |
  Your load test shows a 5% speedup. You merge. Next run shows a 3% regression. The code didn't change. You shipped noise.
  
  Run-to-run variance on cloud instances often hits 8-12% CV. A 5% gain inside that spread is invisible. Before you claim a win: collect 15+ run-level medians per variant, bootstrap 95% CIs for the median, run Mann-Whitney U on run medians (not request-level data), and validate your harness with an A/A test first.
  
  If the confidence intervals overlap by more than 25% of their average width, the result is inconclusive regardless of p-value.
  
  What's the smallest median shift you've been able to reliably detect in your environment?
---
Your load test says the new query plan is 5 percent faster. You merge the PR. Next week the same test shows a 3 percent regression. The code did not change. The infrastructure did not change. The difference is run-to-run noise and you shipped a phantom improvement.

Run-to-run noise comes from CPU frequency scaling, cache warmup, GC pauses, network jitter, hypervisor steal time and a dozen other sources. A single benchmark run is a sample of one. Treating the mean of one run as truth is the same mistake as measuring one user's latency and calling it the p99. You need a distribution of runs and a statistical test that respects the shape of that distribution.

## How much noise is normal

Run the same workload ten times on a quiet box. Collect the median latency of each run. You will see a spread. A typical spread for a stable HTTP service on dedicated hardware is 2 to 4 percent coefficient of variation. On shared cloud instances it can hit 8 to 12 percent. If your claimed speedup sits inside that spread you have not measured a change. You have measured noise.

Coefficient of variation (CV) is the standard deviation divided by the mean expressed as a percentage. For example ten runs with medians in milliseconds of 102, 98, 105, 100, 99, 101, 103, 97, 104, 100 give a mean of 100.9 and a standard deviation of 2.7. CV equals 2.7 divided by 100.9 times 100 equals 2.7 percent. A 5 percent speedup is only 1.85 standard deviations away. That is not significant at the 95 percent level.

## Confidence intervals for the median

The median is robust to outliers. The mean is not. Use the median. To build a confidence interval for the median without assuming a distribution use the bootstrap. Resample your run-level medians with replacement ten thousand times. Take the 2.5th and 97.5th percentiles of the bootstrap medians. That is your 95 percent confidence interval.

In k6 you can export the per-run summary and bootstrap in Python:

```python
import numpy as np
medians = [102, 98, 105, 100, 99, 101, 103, 97, 104, 100]  # ms
boot = np.random.choice(medians, size=(10000, len(medians)), replace=True)
boot_medians = np.median(boot, axis=1)
ci_low, ci_high = np.percentile(boot_medians, [2.5, 97.5])
print(f"95% CI for median: [{ci_low:.1f}, {ci_high:.1f}] ms")
```

If the confidence intervals of the old and new version overlap you cannot claim a difference. Overlap does not automatically mean no difference but it means the evidence is weak. A rule of thumb: if the intervals overlap by more than 25 percent of their average width treat the result as inconclusive.

## Why t-test fails on latency data

Latency distributions are right skewed. They have a hard lower bound at zero and a long tail. The t-test assumes normality of the sampling distribution of the mean. With ten runs the central limit theorem does not save you. The sample mean is pulled by the tail. The t-test will give you a p-value that looks significant when the median has not moved.

Mann-Whitney U (also called Wilcoxon rank-sum) tests whether one distribution is stochastically greater than the other. It makes no normality assumption. It works on the raw request-level latencies or on the run-level medians. Use the run-level medians to avoid pseudoreplication. Pseudoreplication is treating ten thousand requests from one run as ten thousand independent samples. They are not. The run is the experimental unit.

```python
from scipy.stats import mannwhitneyu
old = [102, 98, 105, 100, 99, 101, 103, 97, 104, 100]
new = [95, 93, 97, 94, 96, 92, 98, 94, 96, 95]
stat, p = mannwhitneyu(new, old, alternative='less')
print(f"U={stat}, p={p:.4f}")
```

The alternative 'less' tests if new is stochastically smaller than old. A p-value below 0.05 means the probability of seeing this separation by chance is under 5 percent. In the example above p is 0.0002. The speedup is real.

If you only have five runs per side the test has low power. Power is the probability of detecting a real effect. With five runs per side and a CV of 3 percent you need roughly a 7 percent median shift to reach 80 percent power. Run more iterations or accept a higher false negative rate.

## A/A tests calibrate your noise floor

Before you run an A/B test run an A/A test. Deploy the same build to two identical environments. Run the same workload against both. Compare them with Mann-Whitney U. The p-value should be uniformly distributed between 0 and 1. If you see p-values clustered near zero your test harness has a systematic bias. Maybe one environment gets warmer caches. Maybe the load generator pins to different CPU sockets. Find the bias before you test a real change.

Run at least twenty A/A pairs. Plot the p-values. They should look flat. If they do not, fix the harness. Common fixes: pin CPU affinity, disable turbo boost, warm caches with a pre-run, use dedicated instances, randomise which environment gets the first run.

## Decision checklist

- [ ] Collect at least ten run-level medians per variant. Twenty is better.
- [ ] Compute coefficient of variation. If CV > 5 percent investigate noise sources before comparing.
- [ ] Bootstrap 95 percent confidence intervals for the median. If intervals overlap by more than 25 percent of average width stop. The change is not proven.
- [ ] Run Mann-Whitney U on run-level medians with alternative='less' (or 'greater'). Require p < 0.05.
- [ ] Run an A/A test with the same harness. Verify p-values are uniform. If not, fix the harness and repeat.
- [ ] Report the median shift, the confidence intervals, the U statistic and the p-value. Do not report only the p-value.

## Worked example

Imagine a payment API. Old version medians over fifteen runs: 112, 108, 115, 110, 109, 111, 113, 107, 114, 110, 108, 112, 109, 111, 110. New version medians over fifteen runs: 105, 102, 107, 103, 104, 106, 104, 101, 105, 103, 102, 104, 103, 104, 103.

Old mean median = 110.1 ms. New mean median = 103.5 ms. Shift = 6.6 ms which is 6.0 percent.

Old CV = 2.1 percent. New CV = 1.8 percent. Both low. Good.

Bootstrap 95 percent CI for old: [108.7, 111.5]. For new: [102.3, 104.7]. No overlap. Strong evidence.

Mann-Whitney U: U = 0, p < 0.0001. The new version is stochastically faster.

A/A test with twenty pairs gives p-values spread evenly. Harness is clean.

Conclusion: the 6 percent speedup is real. Ship it.

Now imagine the new version medians were 108, 106, 109, 107, 107, 108, 107, 105, 108, 107, 106, 107, 106, 107, 107. Mean median = 107.0. Shift = 3.1 ms which is 2.8 percent.

Bootstrap CI for new: [105.8, 108.2]. Overlaps old CI [108.7, 111.5] by a small amount. Overlap width is about 0.4 ms. Average CI width is about 2.8 ms. Overlap is 14 percent of average width. Borderline.

Mann-Whitney U: U = 38, p = 0.048. Just under 0.05.

Do not ship. The evidence is thin. Run thirty runs per side. If the p-value drops below 0.01 and the CIs separate then ship. If not, the change is not worth the risk.

## What to avoid

Do not compare single runs. Do not compare means without checking skew. Do not use t-test on request-level data. Do not treat p-value as a probability that the change is good. Do not skip the A/A test. Do not announce a win until the checklist passes.

Statistical rigour is not academic ceremony. It is the difference between shipping a real optimisation and chasing ghosts. The next time a dashboard shows a 5 percent win ask for the confidence interval. If they cannot produce it the win does not exist.
