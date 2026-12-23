# AlphaSurf: On-the-Fly Surface Computations for Protein Representation Learning

- Paper: [2612.37254](https://arxiv.org/abs/2612.37254v1)
- Authors: Victor Gertner, Frédéric Cazals, Vincent Mallet
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.4033
- Topics: Molecular Dynamics, Protein Language Models, Structure Prediction

## Abstract

Learning from protein surfaces is a powerful paradigm comprising two stages: constructing a geometric representation and learning from it. Triangulated molecular surfaces have played a central role in the former, enabling strong predictive performance at the cost of computationally demanding preprocessing. To remove this bottleneck, we introduce AlphaSurf, a simplicial complex proxy for molecular surfaces derived from the boundary of the $α$-complex. Our proxy is optimal in size and computational time, while preserving the essential geometric and semantic information. AlphaSurf integrates on-the-fly computation of tufted complexes with a learning pipeline. It effectively shifts the computational bottleneck from geometric preprocessing to learning, without compromising predictive performance. We illustrate this efficiency with new opportunities for protein surface encoders, including large-scale learning, learning from molecular dynamics trajectories, and on-the-fly data augmentation. The code is available at https://github.com/VictorGtn/AlphaSurf

## Summary (pipeline, original wording)

- **Problem:** Learning from protein surfaces is a powerful paradigm comprising two stages: constructing a geometric representation and learning from it.
- **Method:** To remove this bottleneck, we introduce AlphaSurf, a simplicial complex proxy for molecular surfaces derived from the boundary of the $α$-complex.
- **Key result:** The code is available at https://github.com/VictorGtn/AlphaSurf
- **Claimed novelty:** We illustrate this efficiency with new opportunities for protein surface encoders, including large-scale learning, learning from molecular dynamics trajectories, and on-the-fly data augmentation.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37254v1

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (md_toy); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (md_toy)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To remove this bottleneck, we introduce AlphaSurf, a simplicial complex proxy for molecular surfaces derived from the boundary of the $α$-complex.; We illustrate this efficiency with new opportunities for protein surface encoders, including large-scale learning, learning from molecular dynamics trajectories, and on-the-fly data augmentation.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-37254/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-37254/index.md#reproduction-report)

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
