# Content or Position? How Task Sharing Changes State Tracking Inside Language Models

- Paper: [2612.31118](https://arxiv.org/abs/2612.31118v1)
- Authors: Xin Zhang, Ruoyu Xu, Hanyao Zeng, Victor S. Sheng
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.2738
- Topics: Genomics, Protein Language Models

## Abstract

Training often groups questions sharing a fact, and the model answers them all correctly. However, is the model looking for the fact, or where it usually appears? If the latter, the model still answers ordinary test questions correctly but fails once the fact is moved. We fix a target question asking who holds an object and vary the ratio of auxiliary questions about this object to those about another. We keep the meaning of possession constant and measure how replacing its representation at each layer changes the target answer. We prove that identical predictions, losses, and training gradients can accompany opposite changes in these effects, and derive their response to the training schedule. Experiments train seven pretrained language models from four families in this way on two state-tracking tasks. All trained models answer the target question correctly, yet the positions and layers where they read the fact change in model-specific directions. If the training data always place the fact in one position and all auxiliary questions ask about it, most models rely on that position. They err more often when the fact is written elsewhere. Our framework links task selection during training to a testable change in internal computation.

## Summary (pipeline, original wording)

- **Problem:** However, is the model looking for the fact, or where it usually appears?
- **Method:** However, is the model looking for the fact, or where it usually appears?
- **Key result:** Our framework links task selection during training to a testable change in internal computation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, is the model looking for the fact, or where it usually appears?; If the latter, the model still answers ordinary test questions correctly but fails once the fact is moved.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31118v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We fix a target question asking who holds an object and vary the ratio of auxiliary questions about this object to those about another.; We keep the meaning of possession constant and measure how replacing its representation at each layer changes the target answer.; We prove that identical predictions, losses, and training gradients can accompany opposite changes in these effects, and derive their response to the training schedule.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
