# Pick Two: Soundness, Depth, and Contraction in Learned Hamilton-Jacobi Safety Values

- Paper: [2612.35355](https://arxiv.org/abs/2612.35355v1)
- Authors: Sebastian Theiler, Yiannis Kantaros
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Learned Hamilton-Jacobi (HJ) safety values are increasingly used as safety filters for autonomous systems. To learn these safety values via temporal differences, the safety backup is discounted. We show that discounting these backups forces a trade-off between falsely certifying states that fail in the distant future and being zero on every certified state, thus lacking a gradient to steer a safety filter. Further, we represent most safety values as the least solutions of the same inequality, the discounted safety Bellman inequality, and show they differ only in a running payoff. This payoff is collected in an optimal stopping problem when the episode ends before inspection, and its sign gives conditions for the safety value to be sound, complete, or have depth on the safe set. We also show that for any value that is the fixed point of a stationary $γ$-contraction, two states whose trajectories have identical safety margins for $T$ steps can be separated by more than $δ$ only if $T \ln(1/γ) < \ln(R/δ)$, where $R$ bounds the range of the values. We formalize our results as a trilemma: a value can have at most two of soundness on every system, depth on the safe set, and a stationary contractive backup. We interpret existing methods through the trilemma by identifying the property each loses or how it can circumvent the trilemma by dropping a hypothesis.

## Summary (pipeline, original wording)

_No summary generated._
