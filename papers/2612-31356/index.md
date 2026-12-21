# Optimal Sequential Calibration

- Paper: [2612.31356](https://arxiv.org/abs/2612.31356v1)
- Authors: Georgy Noarov
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2698
- Topics: Molecular Dynamics

## Abstract

We exactly characterize the minimax exponent $γ^*$ for sequential binary calibration in terms of the sign preservation with reuse (SPR) game and a closely related weighted game, and give an efficient anytime forecaster that attains this exponent without knowing its value. Against every adaptive adversary, the forecaster's cumulative $\ell_1$ calibration error is at most $T^{γ^*+o(1)}$ in expectation and with high probability. It randomizes over at most two forecasts per round, takes logarithmic time per round in the worst case and uses $O(T^{1/3})$ space through round $T$. We next construct an oblivious adversary that forces expected error of at least $T^{γ^*-o(1)}$, even if the forecaster knows the joint distribution of the outcome probabilities in advance and sees each probability before forecasting. Thus adaptivity does not change the minimax calibration exponent. Finally, by deriving and analyzing two further characterizations of $γ^*$, we show that \[ 0.58008 < γ^* < 0.60791 . \]

## Summary (pipeline, original wording)

- **Problem:** We exactly characterize the minimax exponent $γ^*$ for sequential binary calibration in terms of the sign preservation with reuse (SPR) game and a closely related weighted game, and give an efficient anytime forecaster that attains this exponent without knowing its value.
- **Method:** Finally, by deriving and analyzing two further characterizations of $γ^*$, we show that \[ 0.58008 < γ^* < 0.60791 .
- **Key result:** Against every adaptive adversary, the forecaster's cumulative $\ell_1$ calibration error is at most $T^{γ^*+o(1)}$ in expectation and with high probability.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $γ^*$; $\ell_1$; $T^{γ^*+o(1)}$; $0.58008 < γ^* < 0.60791 .$
- **Source:** https://arxiv.org/abs/2612.31356v1
- **Key numbers:**
  - 0.58008 reported value — Finally, by deriving and analyzing two further characterizations of $γ^*$, we show that \[ 0.58008 < γ^* < 0.60791 . (source: https://arxiv.org/abs/2612.31356v1)
  - 0.60791 reported value — Finally, by deriving and analyzing two further characterizations of $γ^*$, we show that \[ 0.58008 < γ^* < 0.60791 . (source: https://arxiv.org/abs/2612.31356v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We exactly characterize the minimax exponent $γ^*$ for sequential binary calibration in terms of the sign preservation with reuse (SPR) game and a closely related weighted game, and give an efficient anytime forecaster t; We next construct an oblivious adversary that forces expected error of at least $T^{γ^*-o(1)}$, even if the forecaster knows the joint distribution of the outcome probabilities in advance and sees each probability before; Finally, by deriving and analyzing two further characterizations of $γ^*$, we show that \[ 0.58008 < γ^* < 0.60791 .
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
