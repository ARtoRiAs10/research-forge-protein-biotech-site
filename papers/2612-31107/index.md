# SAE-Locked LoRA: Edit-Specific Sparse-Feature Gradient Routing for Low-Interference Knowledge Editing

- Paper: [2612.31107](https://arxiv.org/abs/2612.31107v1)
- Authors: Rifat Rafiuddin, Faria Zarin Subah
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2691
- Topics: Genomics

## Abstract

Knowledge edits should change a requested behavior without perturbing unrelated behavior, yet a low-rank adapter can alter broad internal directions despite updating few parameters. We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA optimization. Normalized edit-loss gradients select the smallest bounded latent set covering a target attribution mass; only the edit gradient is routed through this fixed set, while preservation gradients use a separate unmasked pass. On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). Under an objective-matched comparison it gains 7.5 locality points over PCA (95% CI [6.7, 8.3]). It reaches 49.8 exact match and 28.5 micro correct_flip on matched ReCoE and retains 91.8% success after 100 sequential edits, versus 18.2% for MEMIT and 8.4% for vanilla LoRA. Cross-backbone and bypass-path tests support the routing mechanism while delimiting its architectural scope.

## Summary (pipeline, original wording)

- **Problem:** Knowledge edits should change a requested behavior without perturbing unrelated behavior, yet a low-rank adapter can alter broad internal directions despite updating few parameters.
- **Method:** We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA optimization.
- **Key result:** On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31107v1
- **Key numbers:**
  - 99.6 reported value — On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). (source: https://arxiv.org/abs/2612.31107v1)
  - 99.8 reported value — On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). (source: https://arxiv.org/abs/2612.31107v1)
  - 89.5 reported value — On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). (source: https://arxiv.org/abs/2612.31107v1)
  - 63.7 reported value — On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). (source: https://arxiv.org/abs/2612.31107v1)
  - 0.16 reported value — On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). (source: https://arxiv.org/abs/2612.31107v1)
  - 0.65 reported value — On CounterFact, the method retains comparable success to vanilla LoRA (99.6 versus 99.8), improves locality (89.5 versus 63.7), and reduces KL drift (0.16 versus 0.65). (source: https://arxiv.org/abs/2612.31107v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce SAE-Locked LoRA, which uses a frozen sparse autoencoder as an edit-specific coordinate system for LoRA optimization.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
