# Learning Theory of Mini-Batch SGD for Two-Layer Kolmogorov-Arnold Networks

- Paper: [2612.39443](https://arxiv.org/abs/2612.39443v1)
- Authors: Puyu Wang, Junyu Zhou, Philipp Liznerski, Yunwen Lei, Marius Kloft
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

In this paper, we develop a unified learning theory for mini-batch stochastic gradient descent with two-layer Kolmogorov-Arnold Networks, covering the entire range of batch sizes, including standard stochastic gradient descent and full-batch gradient descent as special cases. We establish general reference-point bounds for both optimization and population risk. The analysis combines refined control of stochastic gradient fluctuations, which ensures trajectory localization, with localized on-average argument stability for the population risk. Under neural tangent kernel separability with margin $γ$, we obtain a high-probability optimization bound of order $\widetilde{\mathcal O}(1/(γ^2ηT))$, where $η$ is the step size and $T$ is the number of iterations, and a population risk bound of order $\widetilde{\mathcal O}(1/(γ^2n))$ when $ηT\gtrsim n$, where $n$ is the sample size. Both guarantees hold for every batch size with a network width that is polylogarithmic in $n$. We further investigate how the batch size affects the admissible step size, the iteration complexity, and the sample-gradient complexity, identifying a critical batch-size scale $B^*$ that grows logarithmically with $T$. Below this scale, increasing the batch size reduces the iteration complexity bound without changing the order of the sample-gradient complexity bound. Beyond this scale, the iteration complexity bound saturates, while the sample-gradient complexity bound increases with the batch size. Experiments on synthetic data and MNIST show trends consistent with our theoretical findings.

## Summary (pipeline, original wording)

_No summary generated._
