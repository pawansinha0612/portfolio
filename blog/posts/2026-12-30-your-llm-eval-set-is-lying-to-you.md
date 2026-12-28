---
title: Your LLM eval set is lying to you
date: 2026-12-30
summary: Golden sets drift from production traffic. Learn to sample real requests, stratify by intent and risk, version evals with prompts, and report per-slice scores.
description: LLM eval drift: sample production traffic, stratify by intent and risk, version with prompts, report per-slice scores.
tags: LLM, Eval, QA
linkedin: |
  Your LLM eval average is probably lying to you.
  
  A green 0.92 score can hide a 0.40 pass rate on refunds because your golden set was built from last quarter's handwritten examples, not real traffic.
  
  One concrete takeaway: sample production LLM traces, stratify by intent and risk, pin the eval set version to the prompt version, and report per-slice scores. Fail the build if any high-risk slice misses its threshold, even when the blended average looks fine.
  
  An average lets a bad slice hide behind good ones. Per-slice scoring tells you exactly where to fix.
  
  Do you version your eval sets alongside your prompts, or do they live in a spreadsheet nobody updates?
  
  #LLM #Eval #QA
---
Your LLM eval set is lying to you

You run your LLM eval suite every Friday. The dashboard shows a green 0.92 average correctness. On Monday, customers start reporting wrong refund amounts in the support chatbot. The eval set never saw a refund request because it was built from last quarter's handwritten examples.

A single average hides everything that matters. If your golden set is static and your production traffic moves, the score stops measuring behaviour and starts measuring nostalgia. I would treat an LLM eval set like a production dependency: it drifts, it expires, and it must be versioned.

## Why averages lie

Say a test sends 1000 requests through your eval harness. 900 are simple FAQ questions and the model answers 882 correctly. 100 are refund disputes and the model answers 40 correctly. The overall correctness is (882 + 40) / 1000 = 0.922. The dashboard is green.

Now imagine production traffic shifts so half of all chats are refund disputes. The expected real-world correctness becomes (0.5 × 0.98) + (0.5 × 0.40) = 0.69. Your eval said 0.92. The live system delivers 0.69. The gap is not a modelling error; it is a sampling error.

Distribution shift is when the production input distribution changes over time while the eval set stays static. Golden sets built from handwritten examples almost never match the long tail of real user behaviour. They over-represent happy paths and under-represent edge cases that cost money when they fail. The result is a vanity metric that rewards you for passing tests you wrote yourself.

## Sample real traffic, not memory

I would start by exporting production LLM traces. Pull the last seven days of request and response pairs from your logging pipeline, redact PII, and de-duplicate exact repeats. This gives you the actual distribution of intents, phrasings, and failure modes.

Do not take a plain random sample. Stratified sampling is dividing a population into subgroups and drawing samples from each so every group is represented. If refunds are 5 percent of traffic but 40 percent of your support cost, they must be at least 40 percent of your eval set, or large enough to give a statistically meaningful slice. Rare intents need intentional oversampling, otherwise they never appear.

Reservoir sampling keeps a fixed-size random sample from a stream of unknown length. It is useful for continuous trace collection, but it does not solve stratification. You still need to carve the sample by intent and risk before you label it.

Survivorship bias is when logged traffic only contains requests that reached the model, missing failures that happened before inference. Check whether your logs drop timeouts, blocked requests, or malformed payloads. If they do, your sample is already lying before you label it.

## Stratify by intent and risk

Not all errors are equal. A wrong store opening hour is annoying. A wrong refund amount is expensive. I would label every sampled trace with two fields: intent and risk.

Intent is the user goal: refund, password reset, billing query, general FAQ. Risk is the blast radius if the model gets it wrong: low, medium, high. A high-risk slice must clear a higher bar than a low-risk slice, even if it is small.

Here is how I would organise the set:

| Slice | Intent | Risk | Share of eval set | Pass threshold |
|---|---|---|---|---|
| A | Refund | High | 25% | 0.98 |
| B | Billing | Medium | 20% | 0.95 |
| C | FAQ | Low | 55% | 0.90 |

The overall average is now meaningless unless every slice passes. If slice A scores 0.85, the build fails, even if the blended average is 0.93.

## Version the set alongside the prompt

A prompt change can silently break behaviour on a slice you are not watching. I would pin the eval set version to the prompt version in Git. When the prompt moves from v1.2 to v1.3, the eval set moves with it. The CI pipeline runs the pinned set against the new prompt and compares per-slice scores to the baseline.

This catches two failure modes at once. First, prompt drift: the same model behaves differently because the instructions changed. Second, model drift: the same prompt behaves differently because the underlying model was updated. Without versioning, you cannot tell which one happened. Semantic drift is when the meaning of a stable prompt changes because the model behind it was replaced or fine-tuned.

## Report per-slice scores, not one number

One average lets a bad slice hide behind good ones. I would fail the build if any high-risk slice falls below its threshold, regardless of the blended score.

Here is a sketch that reads JSONL traces and prints per-slice correctness:

```python
# Sketch: per-slice correctness from JSONL traces
import json
from collections import defaultdict

slices = defaultdict(lambda: {"correct": 0, "total": 0})

with open("traces.jsonl") as f:
    for line in f:
        rec = json.loads(line)
        key = (rec["intent"], rec["risk"])
        slices[key]["total"] += 1
        if rec["correct"]:
            slices[key]["correct"] += 1

for key, v in slices.items():
    rate = v["correct"] / v["total"] if v["total"] else 0.0
    print(f"{key}: {rate:.3f} ({v['correct']}/{v['total']})")
```

The output tells you exactly where to investigate. If refunds score 0.61 and FAQs score 0.97, you do not tune the model globally. You fix the refund path.

## A checklist you can use today

- Export seven days of production LLM traces and redact PII.
- Classify each trace by intent and risk.
- Build a stratified eval set; oversample rare high-risk intents.
- Pin the eval set version to the prompt version in version control.
- Run per-slice scoring in CI and fail the build on any high-risk slice below threshold.
- Review slice drift weekly, not just the headline average.

Your eval set is a mirror of production. If the mirror does not move when production moves, it is not measuring quality. It is measuring history.
