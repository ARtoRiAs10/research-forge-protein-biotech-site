# Three design choices that can undermine treatment-response GWAS

- Paper: [2612.35057](https://arxiv.org/abs/2612.35057v1)
- Authors: Zachary R. McCaw, Anthony P. Khawaja, Dun Jack Fu, Hugues Aschard, Colm O'Dushlaine, Thomas W. Soare, George Davey Smith
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.3157
- Topics: Lab Automation

## Abstract

Genetic studies of treatment response aim to discover loci and inform treatment selection. A common approach models percentage change from baseline, adjusts for the baseline measurement, and analyzes treated participants alone. This design raises three distinct problems. First, a constant per-allele association with percentage change forces the association on the follow-up scale to be proportional to baseline. When that restriction is wrong, it can distort association estimates and complicate comparisons across cohorts. Second, adjusting for a heritable baseline can induce collider bias, creating, masking, or reversing genetic associations. Third, restricting analysis to treated participants can induce selection bias and makes it impossible to distinguish prognostic associations from those predictive of treatment response. These problems can lead to false discoveries, missed signals, and unsupported claims about who benefits from treatment. We illustrate the proportionality constraint using a published study of weight loss after glucagon-like peptide-1 receptor agonist therapy. By construction, the model implies a per-allele difference in follow-up body mass index 1.8 times as large at a baseline of 45 as at 25. We show how to derive standardized relative changes from a direct model of follow-up and compare treatment effects across genotypes.

## Summary (pipeline, original wording)

- **Problem:** This design raises three distinct problems.
- **Method:** We show how to derive standardized relative changes from a direct model of follow-up and compare treatment effects across genotypes.
- **Key result:** We illustrate the proportionality constraint using a published study of weight loss after glucagon-like peptide-1 receptor agonist therapy.
- **Claimed novelty:** First, a constant per-allele association with percentage change forces the association on the follow-up scale to be proportional to baseline.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35057v1
- **Key numbers:**
  - 1.8 reported value — By construction, the model implies a per-allele difference in follow-up body mass index 1.8 times as large at a baseline of 45 as at 25. (source: https://arxiv.org/abs/2612.35057v1)
  - 45 reported value — By construction, the model implies a per-allele difference in follow-up body mass index 1.8 times as large at a baseline of 45 as at 25. (source: https://arxiv.org/abs/2612.35057v1)
  - 25 reported value — By construction, the model implies a per-allele difference in follow-up body mass index 1.8 times as large at a baseline of 45 as at 25. (source: https://arxiv.org/abs/2612.35057v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: First, a constant per-allele association with percentage change forces the association on the follow-up scale to be proportional to baseline.; We illustrate the proportionality constraint using a published study of weight loss after glucagon-like peptide-1 receptor agonist therapy.; By construction, the model implies a per-allele difference in follow-up body mass index 1.8 times as large at a baseline of 45 as at 25.; We show how to derive standardized relative changes from a direct model of follow-up and compare treatment effects across genotypes.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
