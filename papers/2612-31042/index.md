# Robust neural inference for gravitational waves through test-time adaptation

- Paper: [2612.31042](https://arxiv.org/abs/2612.31042v1)
- Authors: Maximilian Dax, Stephen R. Green, Annalena Kofler, Nihar Gupte, Lorenzo Pompili, Alexandre Göttel, Michael Pürrer, Aldo Gamboa, Jonathan Gair, Jakob H. Macke, Alessandra Buonanno, Bernhard Schölkopf, Simon Buchholz
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.2789
- Topics: Molecular Dynamics

## Abstract

We improve the efficiency, robustness, and scope of neural gravitational-wave inference. Building on networks pretrained on simulations, we develop two techniques that refine their predictions at test time, using the likelihood for the specific observation of interest. First, we introduce unchaining, a neural framework for likelihood marginalization, which here averages out network errors on all parameters that do not enter the waveform model. This raises typical importance sampling efficiencies more than tenfold, to above 50%, enabling complete analyses with fewer than $10^4$ waveform evaluations. Second, test-time training optimizes the network to match its own likelihood-weighted predictions, which resolves the remaining failure cases and adapts to settings not seen in pretraining. The resulting DINGO-Unchained approach then extends to analyses that have previously been infeasible for neural inference. We analyze a neutron star-black hole merger within minutes, recover a tight posterior for a simulated event with a signal-to-noise ratio of 1000, and jointly infer eccentricity, spin precession and noise glitches. Our results show that combining simulation-based pretraining with likelihood-based adaptation outperforms either paradigm alone.

## Summary (pipeline, original wording)

- **Problem:** We improve the efficiency, robustness, and scope of neural gravitational-wave inference.
- **Method:** Building on networks pretrained on simulations, we develop two techniques that refine their predictions at test time, using the likelihood for the specific observation of interest.
- **Key result:** We improve the efficiency, robustness, and scope of neural gravitational-wave inference.
- **Claimed novelty:** First, we introduce unchaining, a neural framework for likelihood marginalization, which here averages out network errors on all parameters that do not enter the waveform model.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Second, test-time training optimizes the network to match its own likelihood-weighted predictions, which resolves the remaining failure cases and adapts to settings not seen in pretraining.
- **Limitations:** Second, test-time training optimizes the network to match its own likelihood-weighted predictions, which resolves the remaining failure cases and adapts to settings not seen in pretraining.
- **Datasets:** none
- **Equations (LaTeX):** $10^4$
- **Source:** https://arxiv.org/abs/2612.31042v1
- **Key numbers:**
  - 50 reported value (%) — This raises typical importance sampling efficiencies more than tenfold, to above 50%, enabling complete analyses with fewer than $10^4$ waveform evaluations. (source: https://arxiv.org/abs/2612.31042v1)
  - 10 reported value — This raises typical importance sampling efficiencies more than tenfold, to above 50%, enabling complete analyses with fewer than $10^4$ waveform evaluations. (source: https://arxiv.org/abs/2612.31042v1)
  - 1000 reported value — We analyze a neutron star-black hole merger within minutes, recover a tight posterior for a simulated event with a signal-to-noise ratio of 1000, and jointly infer eccentricity, spin precession and no (source: https://arxiv.org/abs/2612.31042v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (md_toy)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (md_toy); +1: practical cues: prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We improve the efficiency, robustness, and scope of neural gravitational-wave inference.; Building on networks pretrained on simulations, we develop two techniques that refine their predictions at test time, using the likelihood for the specific observation of interest.; First, we introduce unchaining, a neural framework for likelihood marginalization, which here averages out network errors on all parameters that do not enter the waveform model.; The resulting DINGO-Unchained approach then extends to analyses that have previously been infeasible for neural inference.; We analyze a neutron star-black hole merger within minutes, recover a tight posterior for a simulated event with a signal-to-noise ratio of 1000, and jointly infer eccentricity, spin precession and noise glitches.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
