# From DMPs to DMRs: CMEnt, Characterization of Methylation through positional ENTanglement

- Paper: [10-64898-2026-12-17-774797](https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)
- Authors: Lemonidis, V., Op de Beeck, K., Vandamme, T., Vermeesch, J. R., Van Camp, G., Ibrahim, J.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.4146
- Topics: Genomics, Molecular Dynamics

## Abstract

Motivation: DNA methylation changes often affect neighboring CpGs. Regional analysis requires methods that can assemble independently selected differentially methylated positions (DMPs) while retaining links to their supporting evidence. Results: We present CMEnt (Characterization of Methylation through positional Entanglement), an R/Bioconductor package that assembles differentially methylated regions (DMRs) from user-defined seeds using within-group methylation correlations. CMEnt supports methylation arrays and sequencing data, including disk-backed Oxford Nanopore Technologies (ONT) datasets. Simulations showed competitive recovery of injected DMRs, with the highest mean base-pair F1-score and intersection over union in the ONT benchmark. Applications to acute myeloid leukemia and pancreatic ductal adenocarcinoma demonstrated regional summarization and functional annotation of differential methylation. In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. Availability and implementation: https://github.com/CMG-UA/CMEnt.

## Summary (pipeline, original wording)

- **Problem:** Motivation: DNA methylation changes often affect neighboring CpGs.
- **Method:** Results: We present CMEnt (Characterization of Methylation through positional Entanglement), an R/Bioconductor package that assembles differentially methylated regions (DMRs) from user-defined seeds using within-group methylation correlations.
- **Key result:** Simulations showed competitive recovery of injected DMRs, with the highest mean base-pair F1-score and intersection over union in the ONT benchmark.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** ONT
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1
- **Key numbers:**
  - 61 reported value — In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)
  - 187 reported value — In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)
  - 6.57 reported value — In a whole-genome ONT dataset, CMEnt assembled 61,187 DMRs from 6.57 million retained seeds in approximately three hours. (source: https://www.biorxiv.org/content/10.64898/2026.12.17.774797v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (md_toy)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (md_toy); +1: practical cues: benchmark, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Results: We present CMEnt (Characterization of Methylation through positional Entanglement), an R/Bioconductor package that assembles differentially methylated regions (DMRs) from user-defined seeds using within-group me
- Inputs: paper abstract and metadata; dataset: ONT; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/10-64898-2026-12-17-774797/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/10-64898-2026-12-17-774797/index.md#reproduction-report)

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
