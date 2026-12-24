# Local sheaf spectral analysis of protein-ligand binding energies

- Paper: [2612.39648](https://arxiv.org/abs/2612.39648v1)
- Authors: Jian Liu, Xiugui Liu, Hongsong Feng
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Protein--ligand binding affinity depends on the spatial arrangement of atoms at the binding interface. At a fixed distance threshold, distinct arrangements can yield the same contact graph. We develop the persistent local sheaf Laplacian (PLSL) to capture the geometry and topology of atom-centered neighborhoods across scales. At each simplex, the local sheaf Laplacian is unitarily equivalent, up to a degree shift, to the Laplacian of the induced sheaf on its augmented link. Inverse-distance weights in the restriction maps allow the positive spectrum to distinguish geometrically distinct neighborhoods with identical contacts. For two thresholds, the PLSL kernel is naturally isomorphic to the space of local sheaf cohomology classes at the smaller threshold that extend to the larger one. We also construct local harmonic sheaves that recover global sheaf cohomology when local cohomology is concentrated in a single degree. To predict protein--ligand binding affinity, we pool local spectral statistics across atoms at each threshold, separately for the complex and the isolated ligand. A gradient-boosted tree regressor using these local sheaf spectral (LSS) descriptors achieves Pearson correlations of 0.820, 0.800, and 0.843 on PDBbind-v2007, v2013, and v2016, respectively. On ATOM3D, the correlations are 0.626 on LBA30 and 0.796 on LBA60. Averaging LSS predictions with those of a sequence-based model improves correlation and reduces root-mean-square error on all three PDBbind benchmarks and LBA60 but worsens both metrics on LBA30.

## Summary (pipeline, original wording)

_No summary generated._
