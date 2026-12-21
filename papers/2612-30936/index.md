# Probabilistic Reconstruction of Cosmic Fields from Galaxy Point-Cloud Data

- Paper: [2612.30936](https://arxiv.org/abs/2612.30936v1)
- Authors: Oleg Savchenko, Yannick Wishaupt, Christoph Weniger
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2752
- Topics: Molecular Dynamics

## Abstract

Reconstructing cosmic fields from large-scale structure data is a key problem in cosmology, and it becomes especially challenging on small scales, where nonlinear evolution, baryonic effects, and the discreteness of galaxy catalogs make explicit likelihood modeling difficult. We present a simulation-based method for probabilistic field reconstruction from sparse galaxy point-cloud data that is applicable to general non-differentiable simulators. The method combines graph neural network embeddings of the input galaxy catalog with a structured Gaussian neural posterior model, enabling efficient training and sampling while yielding a tractable approximation to the posterior over dark matter field initial conditions (ICs). We validate the method on simulated galaxy catalogs by comparing the resulting samples with the true underlying ICs using field-level comparisons, summary statistics, and resimulation-based consistency checks. Our results show that the method recovers the dominant structure of the ICs and reconstructs the corresponding present-day dark matter field with good fidelity, making it a promising step toward probabilistic reconstruction from sparse galaxy catalogs.

## Summary (pipeline, original wording)

- **Problem:** Reconstructing cosmic fields from large-scale structure data is a key problem in cosmology, and it becomes especially challenging on small scales, where nonlinear evolution, baryonic effects, and the discreteness of galaxy catalogs make explicit likelihood modeling difficult.
- **Method:** We present a simulation-based method for probabilistic field reconstruction from sparse galaxy point-cloud data that is applicable to general non-differentiable simulators.
- **Key result:** Our results show that the method recovers the dominant structure of the ICs and reconstructs the corresponding present-day dark matter field with good fidelity, making it a promising step toward probabilistic reconstruction from sparse galaxy catalogs.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30936v1

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (md_toy); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (md_toy); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a simulation-based method for probabilistic field reconstruction from sparse galaxy point-cloud data that is applicable to general non-differentiable simulators.; We validate the method on simulated galaxy catalogs by comparing the resulting samples with the true underlying ICs using field-level comparisons, summary statistics, and resimulation-based consistency checks.; Our results show that the method recovers the dominant structure of the ICs and reconstructs the corresponding present-day dark matter field with good fidelity, making it a promising step toward probabilistic reconstruct
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
