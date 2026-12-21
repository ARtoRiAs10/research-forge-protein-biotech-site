# Fast INR Training by NTK Preconditioning without the NTK

- Paper: [2612.31098](https://arxiv.org/abs/2612.31098v1)
- Authors: Ido Nitzan Hidekel, Dan Raviv
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2746
- Topics: Genomics, Protein Language Models

## Abstract

Implicit neural representations (INRs) learn fine detail slowly. Gradient training favors the large-eigenvalue directions of the network's neural tangent kernel (NTK), which typically correspond to low frequencies, so high frequencies are learned last, a phenomenon called spectral bias. Preconditioning the gradients can balance the NTK spectrum and speed up convergence, but current methods build and eigendecompose a sampled kernel at every step, which is expensive and grows quickly with resolution. To avoid this cost, we present Fourier-shell damping (FSD). Spectral bias concerns how fast each signal frequency is learned, and for INRs the frequencies are known in advance from the domain. FSD therefore needs no NTK eigenvectors. It measures only the network's NTK rate in each frequency band, with backward passes or, in its forward-mode variant FSD-J, with Jacobian-vector products, and balances convergence in the frequency basis with two FFTs, leaving the network unchanged. In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them for at most 10% extra cost per step. FSD is a cheap add-on to state-of-the-art INRs such as FINER and FR-INR, at least halves the training time of panoramas and video, and at 6.3 megapixels one FSD step costs a sixth of an IGA step. Code will be released.

## Summary (pipeline, original wording)

- **Problem:** Implicit neural representations (INRs) learn fine detail slowly.
- **Method:** To avoid this cost, we present Fourier-shell damping (FSD).
- **Key result:** In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them for at most 10% extra cost per step.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31098v1
- **Key numbers:**
  - 8 reported value (x) — In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them fo (source: https://arxiv.org/abs/2612.31098v1)
  - 10 reported value (%) — In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them fo (source: https://arxiv.org/abs/2612.31098v1)
  - 6.3 reported value — FSD is a cheap add-on to state-of-the-art INRs such as FINER and FR-INR, at least halves the training time of panoramas and video, and at 6.3 megapixels one FSD step costs a sixth of an IGA step. (source: https://arxiv.org/abs/2612.31098v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Preconditioning the gradients can balance the NTK spectrum and speed up convergence, but current methods build and eigendecompose a sampled kernel at every step, which is expensive and grows quickly with resolution.; To avoid this cost, we present Fourier-shell damping (FSD).; In image fitting, FSD-J reaches tuned Adam's final quality in under half the time on every architecture, up to 8x faster, and beats the baseline, Inductive Gradient Adjustment (IGA), on all of them for at most 10% extra ; FSD is a cheap add-on to state-of-the-art INRs such as FINER and FR-INR, at least halves the training time of panoramas and video, and at 6.3 megapixels one FSD step costs a sixth of an IGA step.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
