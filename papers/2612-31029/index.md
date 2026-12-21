# A Competitive Mean Absolute Error Does Not Demonstrate Localization: Control Protocol and Benchmarks for Sensor-Agnostic Underwater Acoustic Localization With Prior-Data Fitted Networks

- Paper: [2612.31029](https://arxiv.org/abs/2612.31029v1)
- Authors: Fernando Fernández Salvador, Philipp Dahlinger, Juan Parras, Gerhard Neumann
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.2795
- Topics: Lab Automation

## Abstract

Learned underwater acoustic localizers are usually compared by their mean absolute error (MAE). On a simulated benchmark, however, a competitive MAE does not show that a model localizes from the acoustics: it can also be reached through shortcuts the generator leaves open, such as recognizing source trajectories seen in training or extrapolating a track. We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite. Replacing the acoustic signal with noise multiplies the error of the first by 24 and leaves the second unchanged, whereas shuffling the context multiplies the error of the second by ten. We propose a control protocol that separates such models. Input-side controls test whether a trained model uses its acoustic features and the order of its context. A data-side control retrains it with the repeated trajectories removed. Two benchmarks give every deployment its own trajectories and hold out one factor each, the hydrophone layout and the propagation environment. We apply the protocol to Neural Processes with and without a spatial front end that makes them agnostic to the number and order of hydrophones. Trained on the same data, a recurrent model ignores the acoustics without this front end and uses them with it. A Prior-Data Fitted Network with the same front end uses the acoustics and generalizes to unseen deployments and environments. It matches the error of the strongest recurrent model, but does not depend on the order of its context: breaking that order multiplies the recurrent model's error by more than six while leaving the PFN's unchanged.

## Summary (pipeline, original wording)

- **Problem:** On a simulated benchmark, however, a competitive MAE does not show that a model localizes from the acoustics: it can also be reached through shortcuts the generator leaves open, such as recognizing source trajectories seen in training or extrapolating a track.
- **Method:** We propose a control protocol that separates such models.
- **Key result:** We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite.
- **Claimed novelty:** Replacing the acoustic signal with noise multiplies the error of the first by 24 and leaves the second unchanged, whereas shuffling the context multiplies the error of the second by ten.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** On a simulated benchmark, however, a competitive MAE does not show that a model localizes from the acoustics: it can also be reached through shortcuts the generator leaves open, such as recognizing source trajectories seen in training or extrapolating a track.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31029v1
- **Key numbers:**
  - 11 reported value (%) — We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite. (source: https://arxiv.org/abs/2612.31029v1)
  - 24 reported value — Replacing the acoustic signal with noise multiplies the error of the first by 24 and leaves the second unchanged, whereas shuffling the context multiplies the error of the second by ten. (source: https://arxiv.org/abs/2612.31029v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Learned underwater acoustic localizers are usually compared by their mean absolute error (MAE).; We exhibit two models whose MAEs differ by only 11% but whose mechanisms are opposite.; Replacing the acoustic signal with noise multiplies the error of the first by 24 and leaves the second unchanged, whereas shuffling the context multiplies the error of the second by ten.; We propose a control protocol that separates such models.; We apply the protocol to Neural Processes with and without a spatial front end that makes them agnostic to the number and order of hydrophones.; It matches the error of the strongest recurrent model, but does not depend on the order of its context: breaking that order multiplies the recurrent model's error by more than six while leaving the PFN's unchanged.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
