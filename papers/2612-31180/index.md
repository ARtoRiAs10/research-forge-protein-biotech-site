# Walking and Running on Yielding and Fluidizing Ground

- Paper: [2612.31180](https://arxiv.org/abs/2612.31180v1)
- Authors: Feifei Qian, Tingnan Zhang, Chen Li, Pierangelo Masarati, Aaron M. Hoover, Paul Birkmeyer, Andrew Pullin, Ronald S. Fearing, Daniel I. Goldman
- Published: 2026-12-18 · Venue: Proceedings of Robotics: Science and Systems (2012), VIII
- Citations: 7 (0 influential)
- Rank: #12 · Score: 0.4016
- Topics: Molecular Dynamics

## Abstract

We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to 50 cm/s (5 body length/s), approaching the performance of small, high-performing, desert-dwelling lizards. To reveal how the robot achieves this high performance, we use high speed imaging to capture kinematics, and develop a numerical multi-body simulation of the robot coupled to an experimentally validated discrete element method (DEM) simulation of the granular media. Average forward speeds measured in both experiment and simulation agreed well, and increased non-linearly with stride frequency, reflecting a change in the mode of propulsion. At low frequencies, the robot used a quasi-static "rotary walking" mode, in which the granular material yielded as the legs penetrated and then solidified once vertical force balance was achieved. At high frequencies, duty factor decreased below 0.5 and aerial phases occurred. The propulsion mechanism was qualitatively different: the robot ran rapidly by utilizing the speed-dependent fluid-like inertial response of the material. We also used our simulation tool to vary substrate parameters that were inconvenient to vary in experiment (e.g., granular particle friction) to test performance and reveal limits of stability of the robot. Using small robots as physical models, our study reveals a mechanism by which small animals can achieve high performance on granular substrates, which in return advances the design and control of small robots in deformable terrains.

## Summary (pipeline, original wording)

- **Problem:** We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to 50 cm/s (5 body length/s), approaching the performance of small, high-performing, desert-dwelling lizards.
- **Method:** To reveal how the robot achieves this high performance, we use high speed imaging to capture kinematics, and develop a numerical multi-body simulation of the robot coupled to an experimentally validated discrete element method (DEM) simulation of the granular media.
- **Key result:** We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to 50 cm/s (5 body length/s), approaching the performance of small, high-performing, desert-dwelling lizards.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31180v1
- **Key numbers:**
  - 10 reported value — We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to  (source: https://arxiv.org/abs/2612.31180v1)
  - 25 reported value — We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to  (source: https://arxiv.org/abs/2612.31180v1)
  - 50 reported value — We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to  (source: https://arxiv.org/abs/2612.31180v1)
  - 0.5 reported value — At high frequencies, duty factor decreased below 0.5 and aerial phases occurred. (source: https://arxiv.org/abs/2612.31180v1)

## Buildability

- Method family: md_toy
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (md_toy)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (md_toy); +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We study the detailed locomotor mechanics of a small, lightweight robot (DynaRoACH, 10 cm, 25 g) which can move on a granular substrate of closely packed 3 mm diameter glass particles at speeds up to 50 cm/s (5 body leng; To reveal how the robot achieves this high performance, we use high speed imaging to capture kinematics, and develop a numerical multi-body simulation of the robot coupled to an experimentally validated discrete element ; At low frequencies, the robot used a quasi-static "rotary walking" mode, in which the granular material yielded as the legs penetrated and then solidified once vertical force balance was achieved.; The propulsion mechanism was qualitatively different: the robot ran rapidly by utilizing the speed-dependent fluid-like inertial response of the material.; We also used our simulation tool to vary substrate parameters that were inconvenient to vary in experiment (e.g., granular particle friction) to test performance and reveal limits of stability of the robot.; Using small robots as physical models, our study reveals a mechanism by which small animals can achieve high performance on granular substrates, which in return advances the design and control of small robots in deformab
- Inputs: paper abstract and metadata; toy/synthetic inputs per template md_toy
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `md_toy`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-31180/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-31180/index.md#reproduction-report)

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
