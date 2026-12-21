# SPA: A Structured Preference Attribution Framework for LLM-Based Explainable Recommendation

- Paper: [2612.30909](https://arxiv.org/abs/2612.30909v1)
- Authors: Yuxiang Li, Yixin Song, Dazhong Shen, Chao Wang
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.2715
- Topics: Protein Language Models

## Abstract

Large language models (LLMs) provide a promising foundation for jointly performing recommendation and generating personalized explanations. However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction. Existing methods often aggregate multiple preference cues or select them based primarily on semantic relevance, without explicitly assessing how individual cues support the corresponding recommendation. To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation. SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information. It then employs a lightweight factor-conditioned scorer and Shapley attribution to quantify the interaction-specific support of each factor for the current prediction. Finally, SPA incorporates selected factors, signed attribution signals, and scorer-derived interaction representations into an LLM through continuous and textual conditioning, enabling joint recommendation and decision-aligned explanation generation. Experiments on two review-based datasets demonstrate that SPA improves both recommendation performance and explanation quality. Further ablation studies and attribution analyses validate the effectiveness of its main components and show that the generated explanations better capture interaction-relevant fine-grained preferences.

## Summary (pipeline, original wording)

- **Problem:** However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction.
- **Method:** To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation.
- **Key result:** Experiments on two review-based datasets demonstrate that SPA improves both recommendation performance and explanation quality.
- **Claimed novelty:** SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, fluent explanations do not necessarily reflect the preference evidence most relevant to a specific user--item interaction.; To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30909v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this limitation, we propose SPA, a Structured Preference Attribution framework for LLM-based explainable recommendation.; SPA first generates structured preference factors that preserve fine-grained aspect, opinion, polarity, and contextual information.; It then employs a lightweight factor-conditioned scorer and Shapley attribution to quantify the interaction-specific support of each factor for the current prediction.; Finally, SPA incorporates selected factors, signed attribution signals, and scorer-derived interaction representations into an LLM through continuous and textual conditioning, enabling joint recommendation and decision-a
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
