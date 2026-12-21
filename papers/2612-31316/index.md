# FireWatch: Dense Spatiotemporal Survival Prediction of Wildfires

- Paper: [2612.31316](https://arxiv.org/abs/2612.31316v1)
- Authors: Niklas Christoph Koser, Patryk Bartkowiak, Helge Wrede, Enrico Ronchi, Wojtek Pałubicki, S{ö}ren Pirk
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.2757
- Topics: Docking & Drug Discovery

## Abstract

Wildfire preparedness depends on knowing where fire may arrive and how that risk accumulates over days to weeks. We formulate wildfire forecasting as a dense, discrete-time survival prediction task. Our model, FireWatch, uses a spatiotemporal transformer with a neural operator head and a survival loss trained on Earth observation data. This lets us predict the probability of first active-fire detection for each pixel and image patch on each forecast day. The daily hazard value combines local ignition risk with contributions from burning neighbors through a wind-oriented kernel that follows a weather forecast of the coming days. On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575). Additionally, we expand the original benchmark dataset with observations from Europe and also show that our model achieves higher accuracy when adding GEFSv12 weather forecast data. FireWatch, as a single model, can provide cumulative fire-risk maps across varying forecast horizons while outperforming all FireMPC metrics. Code and data will be released.

## Summary (pipeline, original wording)

- **Problem:** Wildfire preparedness depends on knowing where fire may arrive and how that risk accumulates over days to weeks.
- **Method:** We formulate wildfire forecasting as a dense, discrete-time survival prediction task.
- **Key result:** On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575).
- **Claimed novelty:** This lets us predict the probability of first active-fire detection for each pixel and image patch on each forecast day.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31316v1
- **Key numbers:**
  - 0.659 reported value — On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575). (source: https://arxiv.org/abs/2612.31316v1)
  - 0.575 reported value — On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575). (source: https://arxiv.org/abs/2612.31316v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We formulate wildfire forecasting as a dense, discrete-time survival prediction task.; This lets us predict the probability of first active-fire detection for each pixel and image patch on each forecast day.; On held-out years of the Canadian FireMPC benchmark, our architecture achieves patch-level precision-recall AUCs of 0.659 for different future time steps, which outperform the baseline (0.575).; Additionally, we expand the original benchmark dataset with observations from Europe and also show that our model achieves higher accuracy when adding GEFSv12 weather forecast data.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
