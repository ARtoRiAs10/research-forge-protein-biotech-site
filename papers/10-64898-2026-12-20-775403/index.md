# CycloLM: A Cyclic Peptide Language Model for Sequence Generation and Optimization

- Paper: [10-64898-2026-12-20-775403](https://www.biorxiv.org/content/10.64898/2026.12.20.775403v1)
- Authors: Zhao, J., Zhi, N., Liu, Y., Gao, P., Liao, T.-J.
- Published: 2026-12-30 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.3833
- Topics: Protein Language Models

## Abstract

Cyclic peptides are an increasingly important class of therapeutics, but computational design tools have relied mainly on structural inputs, limiting the sequence-based generation and optimization. Here, we introduced CycloLM, a transformer-based cyclic peptide language model trained via masked language modeling on CPSea, a dataset of 2.71 million cyclic peptide sequences spanning three cyclization topologies of mainchain, disulfide, and isopeptide. CycloLMs pseudo-log-likelihood (PLL) was sensitive to residue order and composition, and higher PLL was associated with lower potential energy of modeled structures. We used CycloLM to optimize two peptides, an HIV integrase inhibitor and upain-1, and some candidates had lower modeled potential energy than the wild type. CycloLM provides a sequence-only foundation for cyclic peptide representation, generation, and optimization.

AvailabilityThe source code, trained model weights and example scripts are available at https://github.com/TJLiao/CycloLM and https://doi.org/10.5281/zenodo.25275237.

## Summary (pipeline, original wording)

- **Problem:** Cyclic peptides are an increasingly important class of therapeutics, but computational design tools have relied mainly on structural inputs, limiting the sequence-based generation and optimization.
- **Method:** Here, we introduced CycloLM, a transformer-based cyclic peptide language model trained via masked language modeling on CPSea, a dataset of 2.71 million cyclic peptide sequences spanning three cyclization topologies of mainchain, disulfide, and isopeptide.
- **Key result:** Here, we introduced CycloLM, a transformer-based cyclic peptide language model trained via masked language modeling on CPSea, a dataset of 2.71 million cyclic peptide sequences spanning three cyclization topologies of mainchain, disulfide, and isopeptide.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.20.775403v1
- **Key numbers:**
  - 2.71 reported value — Here, we introduced CycloLM, a transformer-based cyclic peptide language model trained via masked language modeling on CPSea, a dataset of 2.71 million cyclic peptide sequences spanning three cyclizat (source: https://www.biorxiv.org/content/10.64898/2026.12.20.775403v1)
  - 10.5281 reported value — AvailabilityThe source code, trained model weights and example scripts are available at https://github.com/TJLiao/CycloLM and https://doi.org/10.5281/zenodo.25275237. (source: https://www.biorxiv.org/content/10.64898/2026.12.20.775403v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: design, optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we introduced CycloLM, a transformer-based cyclic peptide language model trained via masked language modeling on CPSea, a dataset of 2.71 million cyclic peptide sequences spanning three cyclization topologies of ma; We used CycloLM to optimize two peptides, an HIV integrase inhibitor and upain-1, and some candidates had lower modeled potential energy than the wild type.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
