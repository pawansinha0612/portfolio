---
title: Your latency SLO is lying — use burn-rate alerts instead
date: 2026-12-07
summary: Percentile-based SLOs hide tail latency. Learn to define latency SLIs as good-event ratios, calculate error budgets, and implement multi-window multi-burn-rate alerts that actually wake you up for the right reasons.
description: Define latency SLIs as good-event ratios, compute error budgets, and build multi-window burn-rate alerts with PromQL.
tags: Performance, SRE, Observability, Prometheus
linkedin: |
  Your p99 latency SLO is green but users are screaming. Percentiles hide the tail. A 30-second outage barely moves a 5-minute p99.
  
  Define latency SLIs as a ratio: good requests under threshold divided by total valid requests. This gives you an additive metric that maps directly to an error budget.
  
  Then alert on multi-window burn rates. Page when 1h AND 6h windows burn fast. Ticket when 12h AND 1d windows leak slowly. The AND logic filters spikes that self-heal.
  
  One concrete takeaway: add a minimum-remaining-budget gate to your page alerts so you don't wake up for a 5-minute blip when you have 99% of the monthly budget left.
  
  What latency threshold do you use for your critical APIs and how did you pick it?
---
Your load test says p99 latency is 120 ms. The real p99 experienced by users was 9 seconds. The percentile aggregated across all requests masked a five-minute GC pause that hit 2 percent of traffic. You shipped the release anyway.

Percentile-based SLIs are seductive. They compress a distribution into one number that feels precise. But a p99 over a five-minute window discards the shape of the tail. A single 30-second outage that affects 100 percent of requests during that window barely moves the five-minute p99 if the other four and a half minutes were fast. Your users still saw errors. Your SLO stayed green.

## Latency SLIs must be a ratio of good events

A latency SLI is the proportion of valid requests served faster than a threshold. That is it. No percentiles. No averages. Pick a threshold that represents your user experience target — say 500 ms for a payment API. Every request that completes under 500 ms is good. Every request that exceeds 500 ms or returns a 5xx is bad. The SLI is good divided by total.

This ratio has two properties that percentiles lack. First it is additive across time windows. You can sum good and total counters over an hour a day or a month and the ratio stays correct. Second it maps directly to an error budget. If your SLO target is 99.9 percent good over 30 days you have 0.1 percent of requests as your budget. At 1000 requests per second that is 86 400 bad requests per month. Spend them however you want.

Define the SLI in Prometheus with two counters. One for total requests. One for good requests.

```promql
# Total valid requests
sum(rate(http_requests_total{job="payments-api",code=~"2..|3.."}[5m]))

# Good requests under 500 ms
sum(rate(http_requests_duration_seconds_bucket{job="payments-api",le="0.5"}[5m]))
```

The `le="0.5"` bucket counts requests at or below 500 ms. The ratio of the second to the first is your SLI. Record it as a recording rule so dashboards and alerts share the same definition.

```yaml
- record: sl:latency_good_ratio:rate5m
  expr: |
    sum(rate(http_requests_duration_seconds_bucket{job="payments-api",le="0.5"}[5m]))
    /
    sum(rate(http_requests_total{job="payments-api",code=~"2..|3.."}[5m]))
```

## Error budget and burn rate

Error budget is the inverse of the SLO target. For a 99.9 percent SLO over 30 days the budget is 0.001. Burn rate is the rate at which you consume that budget relative to the ideal steady-state consumption. A burn rate of 1 means you are on track to exhaust the budget exactly at the end of the window. A burn rate of 10 means you will exhaust it in 3 days. A burn rate of 100 means 7 hours.

Burn rate = (1 - SLI) / (1 - SLO target)

If your current SLI over the last hour is 99.5 percent and your target is 99.9 percent:

Burn rate = (1 - 0.995) / (1 - 0.999) = 0.005 / 0.001 = 5

You are burning the budget five times faster than sustainable. At that rate the budget lasts 6 days instead of 30.

## Multi-window multi-burn-rate alerts

A single burn-rate alert on a one-hour window is noisy. A brief spike burns budget fast but self-corrects. A sustained moderate burn is more dangerous. Google's SRE workbook recommends alerting on multiple windows simultaneously. The standard set:

| Window | Burn rate threshold | Alert severity |
|--------|---------------------|----------------|
| 1h     | 14.4 (2% budget/hour) | Page |
| 6h     | 6 (2% budget/6h)      | Page |
| 12h    | 3 (2% budget/12h)     | Ticket |
| 1d     | 1 (2% budget/day)     | Ticket |
| 3d     | 0.33 (2% budget/3d)   | Ticket |

The 2 percent budget per window is a tuning knob. It represents the fraction of the total 30-day budget you are willing to lose in that window before being notified. Adjust for your risk tolerance.

The magic is the **AND** across windows. You page only when both the short window and a longer window are burning. This filters spikes that recover quickly. You ticket when a longer window burns without a short-window spike — the slow leak.

PromQL for the 1h + 6h page alert:

```promql
- alert: HighBurnRate1h6h
  expr: |
    (
      (1 - sl:latency_good_ratio:rate1h) / (1 - 0.999) > 14.4
    )
    and
    (
      (1 - sl:latency_good_ratio:rate6h) / (1 - 0.999) > 6
    )
  for: 2m
  labels:
    severity: page
  annotations:
    summary: "Payments API burning error budget fast"
    description: "1h burn rate {{ $value | humanizePercentage }} 6h burn rate also elevated"
```

The `for: 2m` prevents flapping on momentary blips. The recording rules `rate1h` and `rate6h` use the same good-ratio logic over 1h and 6h windows.

```yaml
- record: sl:latency_good_ratio:rate1h
  expr: |
    sum(rate(http_requests_duration_seconds_bucket{job="payments-api",le="0.5"}[1h]))
    /
    sum(rate(http_requests_total{job="payments-api",code=~"2..|3.."}[1h]))

- record: sl:latency_good_ratio:rate6h
  expr: |
    sum(rate(http_requests_duration_seconds_bucket{job="payments-api",le="0.5"}[6h]))
    /
    sum(rate(http_requests_total{job="payments-api",code=~"2..|3.."}[6h]))
```

Repeat for 12h 1d 3d with ticket severity. The 12h rule uses burn rate 3. The 1d rule uses burn rate 1. The 3d rule uses burn rate 0.33.

## Why the thresholds look like that

The thresholds come from the fraction of the 30-day budget each window represents.

30 days = 720 hours. 1 hour is 1/720 of the window. If you burn 2 percent of total budget in 1 hour the burn rate is:

(0.02 * total_budget) / (1/720 * total_budget) = 0.02 * 720 = 14.4

6 hours is 6/720 = 1/120. 2 percent budget in 6 hours:

0.02 * 120 = 2.4 → rounded to 6 for a safety margin

The exact numbers matter less than the principle. Short windows get high thresholds because a brief spike is survivable. Long windows get low thresholds because a sustained leak is fatal.

## Common mistakes

**Using p99 as the SLI.** You lose additivity. You cannot sum p99 across windows. You cannot compute a clean error budget. You will alert on the wrong things.

**Setting the latency threshold too loose.** If 500 ms is your threshold but users perceive degradation at 300 ms your SLO is green while users complain. Pick the threshold from real user experience data not from what the system can easily achieve.

**Counting 4xx as bad.** Client errors are not your reliability problem. Exclude 4xx from both numerator and denominator. Only 5xx and latency violations count.

**Ignoring coordinated omission.** If your load generator pauses during a GC pause it stops sending requests. The measured latency distribution misses the pause entirely. Use a load generator that tracks scheduled send time separately from actual send time (k6 does this with `rps` and `vus` modes). In production your metrics pipeline must not drop samples during high latency. Pushgateway or agent-based scraping can hide the worst moments.

**Alerting on burn rate without a minimum budget remaining.** If you have 99 percent of budget left a burn rate of 100 for five minutes is irrelevant. Add a clause that remaining budget is below a threshold — say 50 percent — before paging.

```promql
- alert: HighBurnRate1h6h
  expr: |
    (
      (1 - sl:latency_good_ratio:rate1h) / (1 - 0.999) > 14.4
    )
    and
    (
      (1 - sl:latency_good_ratio:rate6h) / (1 - 0.999) > 6
    )
    and
    (
      sl:latency_good_ratio:rate30d < 0.9995
    )
  for: 2m
```

The 30-day ratio check ensures you only page when the budget is actually threatened.

## Checklist before you ship

- [ ] SLI defined as good-request ratio with explicit latency threshold
- [ ] Threshold derived from user experience data not system capability
- [ ] 4xx excluded from both good and total counters
- [ ] Recording rules for 5m 1h 6h 12h 1d 3d 30d windows
- [ ] Multi-window burn-rate alerts with AND logic
- [ ] Page alerts on short + medium windows (1h+6h 6h+12h)
- [ ] Ticket alerts on medium + long windows (12h+1d 1d+3d)
- [ ] Minimum remaining budget gate on page alerts
- [ ] Load generator and metrics pipeline tested for coordinated omission
- [ ] Runbook links in alert annotations pointing to budget dashboard

## What to do when the page fires

Open the budget dashboard. Check which window is burning. If only the 1h window is hot it is likely a transient spike — watch for 10 minutes. If the 6h window is also hot you have a sustained incident. Look at the latency histogram heatmap. Is the tail shifting right uniformly or is there a new mode? A new mode often means a downstream dependency degraded. A uniform shift means resource saturation (CPU quota, connection pool, GC).

Correlate with deployment markers. A recent deploy is the first suspect. Roll back if the burn rate started at deploy time and the change is reversible.

If no deploy check capacity. Thread pool saturation, database connection exhaustion, CPU throttling from CFS quota, disk I/O contention. The histogram shape tells you. A sharp cliff at the threshold means a hard timeout. A long exponential tail means queueing.

Document the root cause and the budget consumed. At the end of the month you will know exactly how much budget each incident cost. That data drives the next SLO review.

## The bottom line

Percentile SLIs hide the tail. Ratio SLIs expose it. Error budgets give you a currency. Multi-window burn-rate alerts give you a smoke detector that ignores burnt toast but wakes you for a house fire. Implement the recording rules above. Tune the 2 percent budget fraction to your risk appetite. Stop paging on p99 spikes that self-heal. Start paging when the budget is actually disappearing.
