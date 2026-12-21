# Challenging the Limits of Reliable CNN Classification for a Hidden Long-Range Order

- Paper: [2612.31014](https://arxiv.org/abs/2612.31014v1)
- Authors: Patrick Falk, Christoph Räth, Markus Lange, Arne Raulf, Michael Andreas Klatt
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Hyperuniform materials represent an exotic state of matter that can combine short-range disorder with a hidden long-range order, suppressing density fluctuations as in perfect crystals. While this duality yields exceptional physical properties, it poses a significant challenge for convolutional neural networks (CNNs). This work demonstrates that the reliance of CNNs on local receptive fields creates an inductive bias that renders them ill-equipped to detect global correlations that do not manifest as local structural changes. By tasking a vanilla CNN to distinguish truly- from nearly-hyperuniform particle dispersions, it is shown that accuracy degrades to chance level as local differences vanish. This collapse reveals a critical blind spot of spatial convolution: instead of guessing, the network bases its decisions on features unrelated to hyperuniformity, a form of shortcut learning. To overcome this limitation, a lightweight Fourier-based network is implemented that explicitly captures long-range behavior and consequently maintains near-ceiling accuracy even when structural differences are reduced to single-pixel variations. These findings highlight the necessity of prioritizing spectral representation over model complexity for the reliable classification of materials with hidden global order. They provide a direct link between learned AI weights and physical laws, and they offer a benchmark for explainable AI (XAI) in microstructured materials and beyond.

## Summary (pipeline, original wording)

_No summary generated._
