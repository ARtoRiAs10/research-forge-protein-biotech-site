# One Model, Two Speeds: Self-Distilling Reasoning Marginals into Calibrated Decision Modes

- Paper: [2612.31084](https://arxiv.org/abs/2612.31084v1)
- Authors: Wenliang Zhong, Qi Li, Kushal Kumar, Prashant Mathur, Abhishek Dan, Rob Barton
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2716
- Topics: Genomics

## Abstract

Modern Language Models (LMs) have shown remarkable capabilities in industrial applications. LMs with reasoning are proven to be even more powerful but the expensive and time-consuming reasoning process and uncalibrated decisions undermine their practicality in large-scale production data. Recent calibrated decision models, are trained to make fast calibrated decisions which are promising in large-scale use cases. However, their capability is hindered by the lack of deep thinking. In this paper, we show that a single LM can be both reasoning model and decision model. The core to bridge this gap is our multi-view theory of self consistency. It emits reasoning marginals directly by self-distillation from LMs' own rollouts while preserving the structure of their residual uncertainty. We theoretically study what to distill from reasoning modes to decision modes and conducted experiments to systematically study how reasoning marginals can benefit calibrated decisions. Our two-speed design demonstrates improvement on both accuracy and calibration without reasoning overhead.

## Summary (pipeline, original wording)

- **Problem:** However, their capability is hindered by the lack of deep thinking.
- **Method:** In this paper, we show that a single LM can be both reasoning model and decision model.
- **Key result:** Our two-speed design demonstrates improvement on both accuracy and calibration without reasoning overhead.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, their capability is hindered by the lack of deep thinking.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31084v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, application, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: However, their capability is hindered by the lack of deep thinking.; In this paper, we show that a single LM can be both reasoning model and decision model.; It emits reasoning marginals directly by self-distillation from LMs' own rollouts while preserving the structure of their residual uncertainty.; We theoretically study what to distill from reasoning modes to decision modes and conducted experiments to systematically study how reasoning marginals can benefit calibrated decisions.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
