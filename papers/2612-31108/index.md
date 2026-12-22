# Learning EEG Structure in Its Native Coordinates: Operator-Preconditioned Multi-View Pretraining

- Paper: [2612.31108](https://arxiv.org/abs/2612.31108v1)
- Authors: Honglin Li, Ang Li, Haifeng Liu, Longjie Ran, Zhenyu Wang, Honglin Hu
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #19 · Score: 0.3727
- Topics: Protein Language Models

## Abstract

EEG foundation models aim to learn general-purpose latent representations from raw recordings, yet different physiological structures are not equally easy to discover in a single signal space. We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space. Although a deterministic change of feature space adds no information, it can make target structures more accessible to a finite learner. Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space. Without any learning, our parameter-free operators already perform better than most released pretrained models, underscoring the role of the feature space prior to representation learning. We instantiate this principle as OpView, a modular multi-view EEG foundation model comprising independently pretrained waveform, spectral, cross-spectral, spatial-topographic, and dynamical views whose operators can be extended or replaced to match the invariances of different task families. By separating the contributions of the operator, the architecture, and learning for every view, we show that most of the performance comes from the operator-defined feature spaces, and OpView achieves strong results across multiple EEG paradigms. For EEG foundation models, the feature space is a design choice in its own right, and new operators can direct pretraining toward further structures that decoders use.

## Summary (pipeline, original wording)

- **Problem:** We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a mismatched feature space.
- **Method:** Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space.
- **Key result:** By separating the contributions of the operator, the architecture, and learning for every view, we show that most of the performance comes from the operator-defined feature spaces, and OpView achieves strong results across multiple EEG paradigms.
- **Claimed novelty:** Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in that space.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31108v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, optimization
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We study feature-space mismatch: under finite data, model capacity, optimization, and readout budgets, a task-relevant structure may be present in the EEG signal, yet pretraining struggles to learn latent features in a m; Motivated by this principle, we propose operator preconditioning: a fixed operator first maps raw EEG into an observation space guided by prior knowledge, and self-supervised pretraining then learns latent features in th; We instantiate this principle as OpView, a modular multi-view EEG foundation model comprising independently pretrained waveform, spectral, cross-spectral, spatial-topographic, and dynamical views whose operators can be e; By separating the contributions of the operator, the architecture, and learning for every view, we show that most of the performance comes from the operator-defined feature spaces, and OpView achieves strong results acro
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
