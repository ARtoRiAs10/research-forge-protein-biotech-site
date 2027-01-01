# Beyond First-Success Stopping: Unbiased Estimation of Pass@k Curves

- Paper: [2612.50708](https://arxiv.org/abs/2612.50708v1)
- Authors: Jinchen Guan, Kangcheng Deng
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Repeated sampling can substantially improve the performance of large language models on reasoning and coding tasks. Measuring these gains through the pass@k curve can require millions of generations. Extrapolating from a fitted distribution risks bias. Stopping at the first success preserves unbiasedness but exhausts the budget for every unsolved problem. Can we stop some of these runs early without biasing any point on the curve? We introduce SeqPass, which can continue beyond the first success or stop before observing one. Our Endpoint Coverage theorem gives a sufficient condition for unbiased estimation even when some first-success times are unobservable. The guarantee holds for every problem and every k up to a prescribed horizon, regardless of the prior used to allocate attempts. We quantify how sampling after success reduces variance and derive a sharp variance lower bound for nonnegative unbiased estimates when successes are rare. We replay 25.3 million attempts from 58 public pools. Our uniform-prior policy (U4) rarely stops early on failures alone. At matched expected attempt budgets, it reduces curve RMSE by a median of 64.6% over a capped dynamic beta-binomial baseline.

## Summary (pipeline, original wording)

_No summary generated._
