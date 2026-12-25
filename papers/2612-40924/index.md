# Reinforcement Learning from Outcomes Underpays Checking Evidence and Withholding Rare Forbidden Actions in Tool-Using Agents

- Paper: [2612.40924](https://arxiv.org/abs/2612.40924v1)
- Authors: Yannick Limmer
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #38 · Score: 0.3770
- Topics: Molecular Dynamics

## Abstract

Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes. In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking. Yet a correct guess earns as much as a decision based on evidence, and rare denials give the agent few opportunities to learn when to stop. Replaying the same tool calls under both conditions identifies informative checks that we can reward or insert into other training episodes. On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes. Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial. Giving denied requests more weight in GRPO partially reversed this increase.

## Summary (pipeline, original wording)

- **Problem:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes.
- **Method:** In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checking.
- **Key result:** On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial.
- **Limitations:** Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes.; On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40924v1
- **Key numbers:**
  - 32 reported value — On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes. (source: https://arxiv.org/abs/2612.40924v1)
  - 0.05 reported value — Reducing the share of denied training requests from half to 0.05 raised violation risk in all 5 settings across 4 model families, mainly because agents acted despite evidence of denial. (source: https://arxiv.org/abs/2612.40924v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (md_toy)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (md_toy); +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Motivated by reports of tool-using agents acting without permission, we study why such failures can persist even when training rewards only compliant outcomes.; In paired simulations where one record determines whether to act or seek approval, we prove that the violation rate on denied requests is at least the fraction of authorized requests completed successfully without checki; Replaying the same tool calls under both conditions identifies informative checks that we can reward or insert into other training episodes.; On DojoGrant, 8/32 runs of tuned Group Relative Policy Optimization (GRPO) failed to check consistently, compared with none when we inserted checks from peer episodes.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-40924/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-40924/index.md#reproduction-report)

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
