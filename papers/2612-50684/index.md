# Which Response Should We Label? Evaluating Best-of-$N$ Across Generation Budgets

- Paper: [2612.50684](https://arxiv.org/abs/2612.50684v1)
- Authors: Kang Liu, Jianchen Hu, Yang Liu, Biao Yuan, Suyan Li, Siqi Xiong, Wei Peng, Changwen Huang, Yonglan Yang, Bohao Qu, Haiyan Yin, Zhan Sun
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Best-of-$N$ inference selects the highest-scoring response from $N$ candidates, but evaluating how accuracy scales with $N$ is costly when verification requires human judgment. Given a ranked candidate pool for each question, we study which single response to verify so that the same labels accurately estimate the entire curve. Using each rank's winning probability across budgets, we set fixed verification probabilities before labeling and reweight observed labels or prediction residuals for unbiased estimation. Among unbiased estimators in a rank-only population model with binary labels, active verification reduces the labels required for a given worst-case per-budget variance from linear to logarithmic in the pool size, with a matching lower bound even for adaptive strategies. We also design a precomputed mixture of Best-of-\(k\) selection rules over logarithmically many subset sizes that attains the optimal logarithmic rate. Experiments on mathematical reasoning and news summarization show substantial precision gains over uniform verification at the same labeling cost.

## Summary (pipeline, original wording)

_No summary generated._
