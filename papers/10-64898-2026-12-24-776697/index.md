# Learning conformation-sensitive MSA representations for protein ensemble prediction

- Paper: [10-64898-2026-12-24-776697](https://www.biorxiv.org/content/10.64898/2026.12.24.776697v1)
- Authors: Zhang, J., Xing, E., Cheng, X.
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Protein structure predictors typically favor one or a few conformations, limiting their ability to capture functionally relevant alternative states. Subsampling multiple sequence alignments (MSAs) can diversify AlphaFold2 predictions, but the number of possible subMSAs makes exhaustive evaluation infeasible. Here we introduce MSACLR, a contrastive learning framework that learns representations of MSA variation associated with protein conformational differences. MSACLR combines structure-aware pretraining on the AlphaFold Protein Structure Database with conformation-specific fine-tuning on subMSAs labelled by clusters of their AlphaFold-predicted structures. The learned embedding distinguishes subMSAs associated with distinct predicted conformations and guides MSA sampling. Across 29 proteins with experimentally resolved alternative conformations, MAP-Elites search guided by this embedding generated ensembles with broader structural coverage and higher structural quality scores than AF-Cluster, random MSA subsampling and BioEmu. These findings support using learned MSA representations to explore conformational space, although the physical populations and thermodynamic relevance of the predicted states remain unresolved.

## Summary (pipeline, original wording)

_No summary generated._
