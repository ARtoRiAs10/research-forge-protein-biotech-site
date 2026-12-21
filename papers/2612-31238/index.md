# Learned wait predictions at battery swap stations: online updating helps riders while nightly retraining harms them

- Paper: [2612.31238](https://arxiv.org/abs/2612.31238v1)
- Authors: Toan Thang Nguyen, Daniel Chung, Duc Tran Trung, Doanh Nguyen-Ngoc
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.2835
- Topics: Docking & Drug Discovery

## Abstract

Swap stations for electric motorbikes publish how many charged batteries each cabinet holds, but the display reaches riders with a delay. Riders acting on the same old display can empty the cabinets it shows as full. An app could instead learn the wait at each cabinet from the waits that riders actually meet. We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days. The app predicts the wait from the delayed display and sends each rider to the cabinet with the least travel time plus predicted wait. A predictor shared by all riders and updated after every visit removes the cost of the delay, and a small neural network does better than current counts. Retraining the predictor each night on the previous day alone instead sets off a cycle of two days. Every second day then costs riders more than no information, even at loads where the delayed display does no harm. Blending each nightly fit with the previous model removes this cycle. Under overload only the neural network stays stable, and app users gain most when about half the riders use it.

## Summary (pipeline, original wording)

- **Problem:** We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days.
- **Method:** Riders acting on the same old display can empty the cabinets it shows as full.
- **Key result:** Under overload only the neural network stays stable, and app users gain most when about half the riders use it.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31238v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study such an app with an agent based model of riders and swap cabinets on a district road network in Hanoi over many working days.; A predictor shared by all riders and updated after every visit removes the cost of the delay, and a small neural network does better than current counts.; Every second day then costs riders more than no information, even at loads where the delayed display does no harm.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
