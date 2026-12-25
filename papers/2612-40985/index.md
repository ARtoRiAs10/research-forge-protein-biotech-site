# What Single-Deletion Metabolomics Can and Cannot Validate in a Growth-Coupling Gene-Deletion Database

- Paper: [2612.40985](https://arxiv.org/abs/2612.40985v1)
- Authors: Y-h. Taguchi, Takeyuki Tamura
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.3714
- Topics: Genomics

## Abstract

Growth coupling makes production of a target metabolite a necessary consequence of maximal growth, and databases such as MetNetComp enumerate tens of thousands of gene-deletion strategies. Validation has not followed: confirming a strategy needs the multiple-gene-deletion strain, which no measurement covers at that scale. Single-gene-deletion data gives the additive part of the response, and deletions that moved the metabolome in canceling directions would weaken the combined effect. Two demands follow. The strong demand, that the additive part reproduce the predicted accumulation of the target, is not met: no target among 166 survives correction for multiple testing. The weak demand, that the deletions move the metabolome in non-canceling directions, is met. Raw intensities of 3,784 strains were arranged as a third-order tensor retaining replicates and decomposed by higher-order singular value decomposition. The 945 deletion gene sets reach a median coherence percentile of 0.965 against size-matched random sets. Pool membership, network adjacency, effect magnitude and isozyme redundancy account for little of the elevation, while gene sets sharing an annotated subsystem reproduce 62.8%. Coherence ranks the deletion gene sets above random sets of the same size, with an area under the curve of 0.868, but not above sets differing by one gene.

## Summary (pipeline, original wording)

- **Problem:** Growth coupling makes production of a target metabolite a necessary consequence of maximal growth, and databases such as MetNetComp enumerate tens of thousands of gene-deletion strategies.
- **Method:** Validation has not followed: confirming a strategy needs the multiple-gene-deletion strain, which no measurement covers at that scale.
- **Key result:** The strong demand, that the additive part reproduce the predicted accumulation of the target, is not met: no target among 166 survives correction for multiple testing.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40985v1
- **Key numbers:**
  - 166 reported value — The strong demand, that the additive part reproduce the predicted accumulation of the target, is not met: no target among 166 survives correction for multiple testing. (source: https://arxiv.org/abs/2612.40985v1)
  - 784 reported value — Raw intensities of 3,784 strains were arranged as a third-order tensor retaining replicates and decomposed by higher-order singular value decomposition. (source: https://arxiv.org/abs/2612.40985v1)
  - 945 reported value — The 945 deletion gene sets reach a median coherence percentile of 0.965 against size-matched random sets. (source: https://arxiv.org/abs/2612.40985v1)
  - 0.965 reported value — The 945 deletion gene sets reach a median coherence percentile of 0.965 against size-matched random sets. (source: https://arxiv.org/abs/2612.40985v1)
  - 62.8 reported value (%) — Pool membership, network adjacency, effect magnitude and isozyme redundancy account for little of the elevation, while gene sets sharing an annotated subsystem reproduce 62.8%. (source: https://arxiv.org/abs/2612.40985v1)
  - 0.868 reported value — Coherence ranks the deletion gene sets above random sets of the same size, with an area under the curve of 0.868, but not above sets differing by one gene. (source: https://arxiv.org/abs/2612.40985v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Raw intensities of 3,784 strains were arranged as a third-order tensor retaining replicates and decomposed by higher-order singular value decomposition.; Coherence ranks the deletion gene sets above random sets of the same size, with an area under the curve of 0.868, but not above sets differing by one gene.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
