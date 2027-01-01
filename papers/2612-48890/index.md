# HEP-JEPA2: Dissecting Self-supervised Latent Prediction for Collider Physics

- Paper: [2612.48890](https://arxiv.org/abs/2612.48890v1)
- Authors: Cyrin Neeraj, Jai Bardhan, Abhiram Tilak, Subhadip Mitra
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.4279
- Topics: Molecular Dynamics, Protein Language Models

## Abstract

Self-supervised pretraining on unlabelled jets promises a single encoder for many collider tasks, trained without simulated labels. Joint-embedding predictive architectures (JEPAs) predict the representations of hidden particles from visible ones; because the targets come from the model itself, the prediction task and targets decide what the encoder learns. Here we dissect this behaviour on jets and introduce HEP-JEPA2. Starting from the HEP-JEPA task applied to single particles, we vary one choice at a time and probe what the encoder and teacher retain. We query hidden particles by momentum rank rather than position, deepen the predictor, and mask Cambridge/Aachen subtrees; for the targets, we combine each particle's input features with teacher embeddings at every depth across hidden and visible particles. Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. The resulting encoders save over an order of magnitude of labels and improve background rejection over training from scratch in quark/gluon tagging and in fast and full-simulation ATLAS top tagging. Fine-tuned with all labels and generator-level masses, the deepest model matches the best published supervised tagger on JetClass. On the LHC Olympics anomaly-detection benchmark, a fine-tuned encoder yields the largest signal enhancement once sufficient signal is present, while frozen features with boosted trees remain effective below that. Probing across depth shows that early blocks keep particle-level detail while deep blocks encode prong roles and jet class, illustrating how task and target design can guide label-free pretraining for collider physics. Project website: https://hep-jepa.github.io/

## Summary (pipeline, original wording)

- **Problem:** Self-supervised pretraining on unlabelled jets promises a single encoder for many collider tasks, trained without simulated labels.
- **Method:** Joint-embedding predictive architectures (JEPAs) predict the representations of hidden particles from visible ones; because the targets come from the model itself, the prediction task and targets decide what the encoder learns.
- **Key result:** Here we dissect this behaviour on jets and introduce HEP-JEPA2.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** On the LHC Olympics anomaly-detection benchmark, a fine-tuned encoder yields the largest signal enhancement once sufficient signal is present, while frozen features with boosted trees remain effective below that.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48890v1
- **Key numbers:**
  - 66.3 reported value (%) — Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. (source: https://arxiv.org/abs/2612.48890v1)
  - 80.2 reported value (%) — Together, these changes raise the JetClass frozen linear probe from 66.3% to 80.2%. (source: https://arxiv.org/abs/2612.48890v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (md_toy)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (md_toy); +1: practical cues: design, benchmark, fast
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here we dissect this behaviour on jets and introduce HEP-JEPA2.; Starting from the HEP-JEPA task applied to single particles, we vary one choice at a time and probe what the encoder and teacher retain.; We query hidden particles by momentum rank rather than position, deepen the predictor, and mask Cambridge/Aachen subtrees; for the targets, we combine each particle's input features with teacher embeddings at every depth
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-48890/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-48890/index.md#reproduction-report)

```python
"""Velocity-Verlet integration of a toy Lennard-Jones particle system (dimensionless units).
Educational physics simulation — BIOSAFETY: no biological protocols.
"""
from __future__ import annotations
import numpy as np

EPSILON = 1.0
SIGMA = 1.0
MASS = 1.0


def lj_potential(r):
    sr6 = (SIGMA / r) ** 6
    return 4.0 * EPSILON * (sr6 * sr6 - sr6)


def lj_force_magnitude(r):
    """Radial force magnitude F(r) = -dV/dr (positive = repulsive)."""
    sr6 = (SIGMA / r) ** 6
    return 24.0 * EPSILON / r * (2.0 * sr6 * sr6 - sr6)


def total_energy(pos, vel):
    pe = 0.0
    n = len(pos)
    for i in range(n):
        for j in range(i + 1, n):
            r = float(np.linalg.norm(pos[i] - pos[j]))
            pe += lj_potential(r)
    ke = 0.5 * MASS * float(np.sum(vel * vel))
    return ke + pe, ke, pe


def forces(pos):
    f = np.zeros_like(pos)
    n = len(pos)
    for i in range(n):
        for j in range(n):
            if i == j:
                continue
            d = pos[i] - pos[j]
            r = float(np.linalg.norm(d))
            fmag = lj_force_magnitude(r)
            f[i] += fmag * d / r
    return f


def velocity_verlet(pos, vel, dt=0.002, steps=500):
    pos = np.asarray(pos, dtype=float).copy()
    vel = np.asarray(vel, dtype=float).copy()
    f = forces(pos)
    energies = [total_energy(pos, vel)[0]]
    for _ in range(steps):
        vel = vel + 0.5 * dt * f / MASS
        pos = pos + dt * vel
        f = forces(pos)
        vel = vel + 0.5 * dt * f / MASS
        energies.append(total_energy(pos, vel)[0])
    return pos, vel, np.array(energies)


def dimer_initial(separation=1.12):
    pos = np.array([[0.0, 0.0, 0.0], [separation, 0.0, 0.0]])
    vel = np.array([[0.0, 0.0, 0.0], [0.0, 0.0, 0.0]])
    return pos, vel
```
