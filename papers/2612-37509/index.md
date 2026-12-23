# Sparse Quantum Linear Bandits with Polylogarithmic Regret

- Paper: [2612.37509](https://arxiv.org/abs/2612.37509v1)
- Authors: Jiarui Hu, Wenzhi Chen, Lijun Chen
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study sparse linear bandits with an unknown $s$-sparse parameter $θ\in\mathbb{R}^d$ under quantum reward access, where the learner queries actions through oracles that encode reward distributions. For rewards with variance at most $σ^2$, quantum mean estimation (QME) estimates a reward mean to accuracy $\varepsilon$ using $\widetilde{O}(σ/\varepsilon)$ oracle queries, compared with $\widetilde{O}(σ^2/\varepsilon^2)$ samples for classical estimation. We study how this reduction in query complexity translates into regret bounds for sparse linear bandits. Our algorithms use QME-based group tests to locate nonzero coordinates over successive phases while continually refining the current action to keep regret small. This yields expected regret that grows polylogarithmically in the horizon $T$. On $[-1,1]^d$, the regret is $\widetilde{O}((s^2σ+s\|θ\|_1)\log(2d) \mathrm{polylog} T)$, with polylogarithmic dependence on dimension at fixed sparsity and signal norm. On the Euclidean unit ball, the regret is $\widetilde{O}((s\sqrt{d} σ+s\|θ\|_2\log(2d)) \mathrm{polylog} T)$, sublinear in dimension under the same convention. Our staged-oracle lower bounds establish near-optimal dimension dependence in the regimes considered. Numerical simulations on both action sets show regret trends consistent with our theoretical analysis.

## Summary (pipeline, original wording)

_No summary generated._
