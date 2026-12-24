# Compact Spatiotemporal Representations via Summary Tokens for Human Intracranial Recordings

- Paper: [2612.39699](https://arxiv.org/abs/2612.39699v1)
- Authors: Mohammad Hosseini, Enes Burak Bilgin, Eray Erturk, Alireza Habibzadeh, Alper Ozdemir, Saba Hashemi, Parastoo Azizeddin, Didem Zeynep Unal, Lucine L. Oganesian, Maryam M. Shanechi
- Published: 2026-12-23 · Venue: ICLR 2027
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3720
- Topics: Protein Language Models

## Abstract

Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees. Existing iEEG foundation models typically preserve channel-level structure during pretraining while leaving cross-channel aggregation to downstream adaptation, where labeled data are limited. We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels. During pretraining, an information bottleneck enforces reconstruction through these summary tokens, explicitly encouraging them to capture temporal and population-level structure. For downstream decoding, we use the learned summary representations across a range of iEEG tasks. Our results show that explicitly training the summary representations during pretraining improves downstream transfer across tasks with different spatial requirements. Also, we show that these representations capture task-relevant information and selectively aggregate signals from channels and time patches that contribute to downstream decoding. Finally, across diverse iEEG datasets spanning a wide range of decoding tasks, our model outperforms prior iEEG foundation models.

## Summary (pipeline, original wording)

- **Problem:** Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks that rely on within-channel temporal dynamics and cross-channel population activity to different degrees.
- **Method:** We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregate information within each channel and spatial summary tokens that aggregate information across channels.
- **Key result:** Our results show that explicitly training the summary representations during pretraining improves downstream transfer across tasks with different spatial requirements.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39699v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Intracranial EEG (iEEG) provides high-resolution measurements of human brain activity, but building models that transfer across subjects and tasks is complicated by irregular electrode placement and by downstream tasks t; We introduce a factorized spatiotemporal masked autoencoder for iEEG foundation modeling that preserves channel-level tokens while learning two complementary summary representations: temporal summary tokens that aggregat; For downstream decoding, we use the learned summary representations across a range of iEEG tasks.; Also, we show that these representations capture task-relevant information and selectively aggregate signals from channels and time patches that contribute to downstream decoding.; Finally, across diverse iEEG datasets spanning a wide range of decoding tasks, our model outperforms prior iEEG foundation models.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
