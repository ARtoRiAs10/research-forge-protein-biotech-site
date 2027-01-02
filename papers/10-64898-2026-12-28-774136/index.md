# Training-free augmentation for 100% physical validity

- Paper: [10-64898-2026-12-28-774136](https://www.biorxiv.org/content/10.64898/2026.12.28.774136v1)
- Authors: GUAN, Y., LIU, N., Feng, Y., Chen, J.
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Co-folding models now place biomolecular complexes close to their experimental structures, and leave the local physics unresolved: atoms of different chains occupy the same space, stereocentres are built inverted, and ligand geometry is distorted. Such a structure has to be repaired before it can be minimised into a molecular dynamics run or entered into a free-energy calculation, and its interface reads as an artefact. We formulate physical validity as a feasibility problem. One set of constraints preserves local bond geometry and planarity, while the other imposes lower bounds on interatomic distances and signed volumes at stereocentres. Our method, DUET, uses alternating reflections to search for structures that satisfy both sets. It corrects the clean prediction once per step late in reverse diffusion, using a single particle and requiring no retraining, extra network evaluations or changes to the model's source. Across five benchmarks and 293 targets, Boltz-2 as shipped leaves half of PoseBusters Complex, two thirds to three quarters of two protein-nucleic sets, and twenty-seven of twenty-eight antibody-antigen targets with no valid prediction among five. DUET is valid on every target of all five, at 1.28x the cost of a plain run, with every bounded accuracy column within 0.001 of the unsteered model but one, which is within 0.003.

## Summary (pipeline, original wording)

_No summary generated._
