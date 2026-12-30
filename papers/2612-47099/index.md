# Zero-Shell Imaging (ZSI): Microstructure-informed undersampling of diffusion MRI

- Paper: [2612.47099](https://arxiv.org/abs/2612.47099v1)
- Authors: Santiago Coelho, Els Fieremans, Dmitry S. Novikov
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Purpose: Diffusion MRI is sensitive to both the microstructure of elementary fiber bundles and their orientation distribution within an imaging voxel. Conventional acquisitions repeat a shell of approximately 10 to 100 gradient directions at each combination of diffusion weighting, diffusion time, and other scan parameters. This repeated angular sampling limits the acquisition space that can be explored within a given scan time. Zero-Shell Imaging (ZSI) recovers the signal without complete shells, enabling many MRI contrasts in one scan. Methods: When fiber populations in a voxel share microstructural properties, an acquisition-dependent fiber response kernel convolved with a common fiber orientation distribution describes the signal. ZSI represents the kernel in a sparse basis derived from synthetic responses. Joint estimation across diffusion weightings and directions yields voxelwise signal spherical harmonic coefficients and rotational invariants for arbitrary microstructure. Results: A few basis functions represent both training and unseen kernel families with approximation errors below the evaluated noise. In vivo, ZSI recovers rotational invariants of degrees $\ell=0,2,4$ across 550 combinations of diffusion weighting and diffusion time, each acquired with a single unique direction. Reconstructed signals closely match fully sampled shell references in white and gray matter. Approximate $(2\ell+1)$-fold multiplets in the singular value spectrum across measurements and voxels corroborate the spherical convolution structure. Conclusion: ZSI recovers the diffusion-weighted signal for all directions and scan parameters without prescribing a microstructure model. Replacing complete shells with single-direction measurements reduces directional sampling by one to two orders of magnitude for the same scan parameters, freeing scan time to explore a broader acquisition space.

## Summary (pipeline, original wording)

_No summary generated._
