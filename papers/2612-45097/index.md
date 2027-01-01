# Fire and Forget: Simulating a Spiking GPT-2 Spread Across Unreliable Volunteers

- Paper: [2612.45097](https://arxiv.org/abs/2612.45097v1)
- Authors: Vova Zakharov
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3822
- Topics: Molecular Dynamics

## Abstract

Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes? We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%. If we tell it which copies survived, averaging them gives 34.1%. A receiver that knows only how loud each neuron used to be can adjust the volume locally and reach 33.4%. In the spiking version, silence can also mean that nothing has changed. Losing an increment can throw off a receiver's count for good. With three copies and 10% message loss, sending running totals raises accuracy from 12.0% to 32.2% on short passages. Copies of a neuron then report the same number, so a receiver can keep the newest one from any of them and never ask who survived. With 30% of machines dead as well, that gives 30.4%, the same as averaging a known list of survivors. These are simulations of a small model, with no real network underneath.

## Summary (pipeline, original wording)

- **Problem:** Could a language model too large for any one home computer run on a swarm of volunteers, each hosting a bunch of its neurons and exchanging nothing but spikes?
- **Method:** We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost.
- **Key result:** We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.45097v1
- **Key numbers:**
  - 720 reported value — We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost. (source: https://arxiv.org/abs/2612.45097v1)
  - 30 reported value (%) — With ordinary activations, three copies and 30% of machines dead, the result depends on what the receiver knows. (source: https://arxiv.org/abs/2612.45097v1)
  - 35.3 reported value (%) — If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%. (source: https://arxiv.org/abs/2612.45097v1)
  - 17.1 reported value (%) — If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%. (source: https://arxiv.org/abs/2612.45097v1)
  - 34.1 reported value (%) — If we tell it which copies survived, averaging them gives 34.1%. (source: https://arxiv.org/abs/2612.45097v1)
  - 33.4 reported value (%) — A receiver that knows only how loud each neuron used to be can adjust the volume locally and reach 33.4%. (source: https://arxiv.org/abs/2612.45097v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (md_toy)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (md_toy)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We test the idea in simulation on GPT-2 small, cut into 720 pieces, with machines that die, machines that lie, and messages that get lost.; If it adds what it hears and divides by three, next-token accuracy falls from 35.3% to 17.1%.; If we tell it which copies survived, averaging them gives 34.1%.; Copies of a neuron then report the same number, so a receiver can keep the newest one from any of them and never ask who survived.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-45097/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-45097/index.md#reproduction-report)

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
