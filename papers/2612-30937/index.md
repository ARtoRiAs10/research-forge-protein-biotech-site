# Propagation-Aware Roll-in Training for Long-Horizon World Model Prediction

- Paper: [2612.30937](https://arxiv.org/abs/2612.30937v1)
- Authors: Yunxuan Fang, Zeshan Ma, Yangyang Zuo
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.2725
- Topics: Single-Cell Analysis

## Abstract

World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction. We investigate this process by separating newly introduced prediction errors from the propagation of existing errors and distinguishing physical perturbations from model-generated deviations. This analysis motivates propagation-aware roll-in training (PAT), which augments multi-step dynamics training with offline predictions from a frozen reference model, paired with the time-aligned continuation of their originating trajectories. PAT modifies the training input distribution while preserving the student architecture and inference cost. In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). Mean 50-step NRMSE decreases by 25.73%, with a paired interval spanning zero. State-swap experiments attribute the improvement in the examined divergence cases to the states visited before divergence, suggesting that training on prediction-induced deviations can improve long-horizon reliability through changes in the rollout distribution.

## Summary (pipeline, original wording)

- **Problem:** World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction.
- **Method:** We investigate this process by separating newly introduced prediction errors from the propagation of existing errors and distinguishing physical perturbations from model-generated deviations.
- **Key result:** In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30937v1
- **Key numbers:**
  - 10.12 reported value (%) — In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). (source: https://arxiv.org/abs/2612.30937v1)
  - 95 reported value (%) — In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). (source: https://arxiv.org/abs/2612.30937v1)
  - 1.04 reported value — In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). (source: https://arxiv.org/abs/2612.30937v1)
  - 19.96 reported value (%) — In eight paired HalfCheetah experiments, PAT reduces horizon-averaged propagation MSE in seven seeds, with a median relative reduction of 10.12% (95% bootstrap interval: 1.04--19.96%). (source: https://arxiv.org/abs/2612.30937v1)
  - 50 reported value — Mean 50-step NRMSE decreases by 25.73%, with a paired interval spanning zero. (source: https://arxiv.org/abs/2612.30937v1)
  - 25.73 reported value (%) — Mean 50-step NRMSE decreases by 25.73%, with a paired interval spanning zero. (source: https://arxiv.org/abs/2612.30937v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: World models support planning and decision-making by predicting the future consequences of actions, yet their reliability over extended horizons depends on how errors evolve under recursive prediction.; We investigate this process by separating newly introduced prediction errors from the propagation of existing errors and distinguishing physical perturbations from model-generated deviations.; This analysis motivates propagation-aware roll-in training (PAT), which augments multi-step dynamics training with offline predictions from a frozen reference model, paired with the time-aligned continuation of their ori; Mean 50-step NRMSE decreases by 25.73%, with a paired interval spanning zero.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
