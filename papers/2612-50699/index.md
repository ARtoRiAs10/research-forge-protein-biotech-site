# COVE: Concept Vocabulary Evolution for Streaming Continual Visual Instruction Tuning

- Paper: [2612.50699](https://arxiv.org/abs/2612.50699v1)
- Authors: Zixin Tong, Zhiqiang Gao, Yang Li
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.3716
- Topics: Molecular Dynamics

## Abstract

Continual Visual Instruction Tuning (CVIT) aims to enable multimodal large language models to continuously acquire new vision-language knowledge while retaining previously learned knowledge. Recent studies move toward more realistic streaming settings, where heterogeneous data arrive as interleaved and dynamically evolving distributions. In such streams, both the reuse of accumulated knowledge and the demand for additional adaptation capacity vary over time, making existing network expansion strategies difficult to match to varying adaptation demands. To address this challenge, we propose Concept Vocabulary Evolution (COVE), which organizes continual adaptation as an evolving vocabulary to accommodate varying adaptation demands. Specifically, COVE decomposes each incoming sample over the accumulated vocabulary, selectively refining reusable historical units when they sufficiently represent the sample, while reconstruction residuals drive the discovery of additional units when existing capacity becomes insufficient. Extensive experiments demonstrate that COVE improves continual performance and substantially reduces catastrophic forgetting, while further analyses show that the learned vocabulary dynamically evolves with the changing demands of the stream.

## Summary (pipeline, original wording)

- **Problem:** To address this challenge, we propose Concept Vocabulary Evolution (COVE), which organizes continual adaptation as an evolving vocabulary to accommodate varying adaptation demands.
- **Method:** To address this challenge, we propose Concept Vocabulary Evolution (COVE), which organizes continual adaptation as an evolving vocabulary to accommodate varying adaptation demands.
- **Key result:** Extensive experiments demonstrate that COVE improves continual performance and substantially reduces catastrophic forgetting, while further analyses show that the learned vocabulary dynamically evolves with the changing demands of the stream.
- **Claimed novelty:** Continual Visual Instruction Tuning (CVIT) aims to enable multimodal large language models to continuously acquire new vision-language knowledge while retaining previously learned knowledge.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Recent studies move toward more realistic streaming settings, where heterogeneous data arrive as interleaved and dynamically evolving distributions.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50699v1

## Buildability

- Method family: None
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this challenge, we propose Concept Vocabulary Evolution (COVE), which organizes continual adaptation as an evolving vocabulary to accommodate varying adaptation demands.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
