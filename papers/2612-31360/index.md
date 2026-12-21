# WEAVE: Warp Every Angle via 3D Geometry for Reference-Guided Image Completion

- Paper: [2612.31360](https://arxiv.org/abs/2612.31360v1)
- Authors: Kiet A. Nguyen, Aneesh Vartakavi, Serdar Cellat, Ismini Lourentzou
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2737
- Topics: Genomics

## Abstract

Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully. Existing approaches often require per-scene optimization, pairwise alignment, or a fixed number of reference images, limiting their flexibility and practical use. We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning. WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each reference into the target view. These projections form two complementary conditioning inputs: a merged query warp (Q-Warp) providing a target-aligned estimate, and separate reference warps (R-Warps) retaining view-specific details and disagreements that merging would discard. WEAVE combines these inputs with the original references to resolve cross-view discrepancies and synthesize the missing content. Experiments on MegaDepth and RealBench show consistent improvements with both MM-DiT and U-Net backbones. WEAVE achieves state-of-the-art reconstruction performance on both benchmarks, outperforming scene-finetuned methods on RealBench without test-time optimization.

## Summary (pipeline, original wording)

- **Problem:** Reference-guided image completion uses auxiliary views of a scene to reconstruct missing image content faithfully.
- **Method:** We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning.
- **Key result:** Experiments on MegaDepth and RealBench show consistent improvements with both MM-DiT and U-Net backbones.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31360v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization, benchmark, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce WEAVE, a feed-forward framework that supports variable numbers of references without per-scene fine-tuning.; WEAVE uses camera poses and depths predicted by a strong frozen geometry model to reproject each reference into the target view.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
