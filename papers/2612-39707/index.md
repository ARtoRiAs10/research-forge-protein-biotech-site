# Deriving communication, navigation, and surveillance requirements from a loss-of-separation target: mixed-variable level-set estimation for decentralised UAV separation assurance

- Paper: [2612.39707](https://arxiv.org/abs/2612.39707v1)
- Authors: Muhammad Fazlur Rahman, Kemas Zakaria, Joost Ellerbroek, Jacco Hoekstra
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3846
- Topics: Molecular Dynamics

## Abstract

Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR). Deriving CNS requirements therefore requires identifying combinations of performance that allow a given CDR system to meet a safety target. This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain. Its boundary is estimated using level-set estimation with a mixed-variable Gaussian process. Analytical benchmarks demonstrate the benefit of correlating discrete categories and support the selection of dimension-wise hypersphere correlations. A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery. Velocity accuracy is the principal constraint, while shallow encounters constrain reception probability and fast head-on encounters constrain surveillance range. A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. Independent simulations support this specification at the tested configurations, although uncertainty remains elsewhere in the estimated set. The framework provides a system-design tool for deriving joint CNS requirements conditional on the CDR system, uncertainty models, and encounter domain.

## Summary (pipeline, original wording)

- **Problem:** Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR).
- **Method:** This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain.
- **Key result:** This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Independent simulations support this specification at the tested configurations, although uncertainty remains elsewhere in the estimated set.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-3}$
- **Source:** https://arxiv.org/abs/2612.39707v1
- **Key numbers:**
  - 10 reported value — This paper formulates the requirement as the set of CNS configurations for which the loss-of-separation (LoS) probability does not exceed $10^{-3}$ across a specified encounter domain. (source: https://arxiv.org/abs/2612.39707v1)
  - 500 reported value — A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery. (source: https://arxiv.org/abs/2612.39707v1)
  - 0.8 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)
  - 1.25 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)
  - 30 reported value — A practical specification is selected with a reception probability of at least 0.8, a surveillance range of at least 1.25 km, and position and velocity accuracy bounds of 30 m and 3 m/s or better. (source: https://arxiv.org/abs/2612.39707v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (md_toy)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (md_toy); +1: practical cues: design, benchmark, practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Decentralised separation assurance for uncrewed aerial vehicles (UAVs) relies on communication, navigation, and surveillance (CNS) systems to provide the state information used by conflict detection and resolution (CDR).; A campaign of 500 simulated configurations over six variables then evaluates a CDR system using Modified Voltage Potential resolution and probabilistic recovery.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-39707/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-39707/index.md#reproduction-report)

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
