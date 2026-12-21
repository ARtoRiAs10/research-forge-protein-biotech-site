# FrameSig-MMD: an SE(3) signature kernel distributional metric for protein backbones

- Paper: [2612.31333](https://arxiv.org/abs/2612.31333v1)
- Authors: Barbora Barancikova, Cristopher Salvi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.2744
- Topics: Genomics

## Abstract

In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD. It sees a backbone as a path in SE(3) made of the relative motions between consecutive residues, and compares two sets of backbones by the maximum mean discrepancy (MMD) of a signature kernel for Lie-group-valued paths. The metric is invariant under rigid motions by construction, uses no trained network, has an unbiased estimator, and is approximately an order of magnitude faster to evaluate than the fastest alternative for sets of 100 chains. We test FrameSig-MMD on controlled perturbations of real backbones of increasing strength, and report how often a statistical test detects each perturbation. FrameSig-MMD responds to defects in the local backbone geometry, to coordinate noise and to changes in the composition of a set, which among the other distributional metrics only Protein FID, with its pretrained network, also does. We motivate the metric by comparing models sampled with and without the widely used inference-time modifications, inference annealing and the reduced noise scale, which are known to raise the designability of the samples at the expense of skewing the composition of the generated distribution. FrameSig-MMD confirms this shift for every model we evaluate, and shows that the increase in the distance to real backbones differs widely between models, underlining the importance of principled distributional metrics in the evaluation of these models.

## Summary (pipeline, original wording)

- **Problem:** In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD.
- **Method:** In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD.
- **Key result:** It sees a backbone as a path in SE(3) made of the relative motions between consecutive residues, and compares two sets of backbones by the maximum mean discrepancy (MMD) of a signature kernel for Lie-group-valued paths.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31333v1
- **Key numbers:**
  - 100 reported value — The metric is invariant under rigid motions by construction, uses no trained network, has an unbiased estimator, and is approximately an order of magnitude faster to evaluate than the fastest alternat (source: https://arxiv.org/abs/2612.31333v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, control, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In response to the need for more principled distributional metrics for protein backbone generative models, we propose FrameSig-MMD.; It sees a backbone as a path in SE(3) made of the relative motions between consecutive residues, and compares two sets of backbones by the maximum mean discrepancy (MMD) of a signature kernel for Lie-group-valued paths.; The metric is invariant under rigid motions by construction, uses no trained network, has an unbiased estimator, and is approximately an order of magnitude faster to evaluate than the fastest alternative for sets of 100 ; We test FrameSig-MMD on controlled perturbations of real backbones of increasing strength, and report how often a statistical test detects each perturbation.; We motivate the metric by comparing models sampled with and without the widely used inference-time modifications, inference annealing and the reduced noise scale, which are known to raise the designability of the samples; FrameSig-MMD confirms this shift for every model we evaluate, and shows that the increase in the distance to real backbones differs widely between models, underlining the importance of principled distributional metrics i
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
