# iSOV: an out-of-core format and viewer for cross-platform inspection of cell segmentation in high-resolution spatial transcriptomics

- Paper: [10-64898-2026-12-21-775700](https://www.biorxiv.org/content/10.64898/2026.12.21.775700v1)
- Authors: Xu, Z.-G., Qin, G., Gao, J., Guo, S.
- Published: 2026-12-30 · Venue: bioRxiv
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Cell segmentation assigns transcripts to individual cells, so errors at this stage propagate into downstream analyses of cell state. Direct inspection of native-resolution expression alongside stain images and cell outlines is a straightforward way to spot these artefacts, yet remains difficult in practice because platforms use incompatible file formats, individual chips can contain hundreds of millions of expression records and existing viewers are often tied to a single platform. Here we present iSOV, an out-of-core, cross-platform file format, desktop viewer and command-line interface for inspecting cell outlines against native-resolution expression and stain images. iSOV stores native-resolution records in standard HDF5, sorted by gene and then along a space-filling curve, allowing any gene within a spatial quadtree node to be read as a single contiguous range and aggregated on the fly at coarser zoom levels. On simulated 1 cm2 chips containing 31-958 million expression records, expression-only import used 0.60-0.62 GB of peak memory (0.82 GB when importing a 20,000 x 20,000 stain image and one million outlines alongside 303 million records), and the viewer rendered its initial complete view of the 303-million-record chip in 92 ms using 0.19-0.23 GB of working memory. On a 7.876 GB real Stereo-seq GEF dataset (143.7 million records), iSOV completed import in 22.12 s with 399.7 MB of working memory, producing a 0.372 GB file in which all 48 indexed region queries matched a direct GEF reader. A companion command-line tool exposes the same indexed access with structured JSON output for scripted workflows and automated agents. Across both simulated and vendor datasets, these benchmarks confirm exact count preservation and bounded out-of-core memory usage for interactive visual quality control.

## Summary (pipeline, original wording)

_No summary generated._
