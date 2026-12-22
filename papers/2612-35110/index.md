# Interpretable and Sparse Surrogate Biomarker Discovery

- Paper: [2612.35110](https://arxiv.org/abs/2612.35110v1)
- Authors: Maximilian Schuessler, Min Woo Sun, Jonathan Taylor, Naryeong Kim, Kathleen E. Houlahan, Robert Tibshirani
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.2909
- Topics: Genomics, Molecular Dynamics

## Abstract

Robust feature selection and biomarker discovery remain central challenges in statistical learning, with direct implications for reliable and interpretable prediction in biomedicine and beyond. While supervised statistical learning has primarily focused on identifying sets of optimal predictors (target features), the discovery of surrogate features, i.e., those that carry meaningful signal while being correlated with target features, remains an understudied problem. Here, we develop a post-fitting algorithm using the Lasso and its univariate-guided extension uniLasso to identify surrogate features that preserve predictive performance when substituted for their targets. The algorithm searches a pool of inactive (previously observed but not selected) or newly presented (e.g. from a new data modality) surrogate candidate features, while allowing for the effect of the remaining target features. After removing a given target from the model, it introduces each surrogate candidate in turn and evaluates the resulting model based on a chosen loss function. Because a surrogate must occupy its target's role within a multivariate baseline model, the algorithm prioritizes features carrying genuine signal that overlaps with that of the target feature. This enables sparse and interpretable mappings between individual targets and their surrogates. We further develop a surrogate-specific selective inference approach that accounts for variability in target selection and is applicable to searches among both previously observed and newly available candidate features. Finally, we evaluate our approach in simulations and a large breast cancer study, where our algorithm identifies several previously validated genomic biomarkers as surrogates for the RNA expression of their corresponding genes.

## Summary (pipeline, original wording)

- **Problem:** Robust feature selection and biomarker discovery remain central challenges in statistical learning, with direct implications for reliable and interpretable prediction in biomedicine and beyond.
- **Method:** Here, we develop a post-fitting algorithm using the Lasso and its univariate-guided extension uniLasso to identify surrogate features that preserve predictive performance when substituted for their targets.
- **Key result:** Finally, we evaluate our approach in simulations and a large breast cancer study, where our algorithm identifies several previously validated genomic biomarkers as surrogates for the RNA expression of their corresponding genes.
- **Claimed novelty:** from a new data modality) surrogate candidate features, while allowing for the effect of the remaining target features.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Robust feature selection and biomarker discovery remain central challenges in statistical learning, with direct implications for reliable and interpretable prediction in biomedicine and beyond.; While supervised statistical learning has primarily focused on identifying sets of optimal predictors (target features), the discovery of surrogate features, i.e., those that carry meaningful signal while being correlated with target features, remains an understudied problem.; from a new data modality) surrogate candidate features, while allowing for the effect of the remaining target features.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35110v1

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (md_toy); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (md_toy); +1: practical cues: surrogate, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we develop a post-fitting algorithm using the Lasso and its univariate-guided extension uniLasso to identify surrogate features that preserve predictive performance when substituted for their targets.; We further develop a surrogate-specific selective inference approach that accounts for variability in target selection and is applicable to searches among both previously observed and newly available candidate features.; Finally, we evaluate our approach in simulations and a large breast cancer study, where our algorithm identifies several previously validated genomic biomarkers as surrogates for the RNA expression of their corresponding
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
