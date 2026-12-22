# Large-library docking on personal computers with pyDOCK

- Paper: [10-64898-2026-12-15-774363](https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1)
- Authors: Mawaldi, Z., Kim, J., Wu, Y., Irwin, J. J., Shoichet, B. K.
- Published: 2026-12-19 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3145
- Topics: Docking & Drug Discovery, Lab Automation

## Abstract

Large library molecular docking has enabled the discovery of novel ligands, with both hit-rates and ligand potencies improving as libraries grow from the millions to the billions and beyond. However, docking at this scale is currently limited to high-performance computing clusters and their accompanying infrastructure. Here we introduce pyDOCK, a fast Python re-write and wrapper of the UCSF DOCK 3.8 pipeline, enabling molecular docking and scripting at the tens-of-millions compound scale on personal computers. pyDOCK encompasses all the steps of the DOCK3.8 screening pipeline, reproduces reference DOCK3.8 scores and poses on the DUDE-Z benchmark, and is faster than the original DOCK3.8 binary. To test pyDOCK, we redocked three published campaigns at the 10-, 50-, and 100-million compound scales. Running in the background during normal daily use, the docking screens completed in 28 hours across one Macbook, 3 days on two, and 7 days on three, respectively, recovering almost all previously discovered agonists, with potencies ranging from nanomolar to micromolar. pyDOCK thus seems effective as a platform for large-library docking on commodity hardware, lowering barriers-to-entry to ligand discovery while enabling scripting and rapid development of new docking methods.

## Summary (pipeline, original wording)

- **Problem:** However, docking at this scale is currently limited to high-performance computing clusters and their accompanying infrastructure.
- **Method:** Here we introduce pyDOCK, a fast Python re-write and wrapper of the UCSF DOCK 3.8 pipeline, enabling molecular docking and scripting at the tens-of-millions compound scale on personal computers.
- **Key result:** Here we introduce pyDOCK, a fast Python re-write and wrapper of the UCSF DOCK 3.8 pipeline, enabling molecular docking and scripting at the tens-of-millions compound scale on personal computers.
- **Claimed novelty:** Large library molecular docking has enabled the discovery of novel ligands, with both hit-rates and ligand potencies improving as libraries grow from the millions to the billions and beyond.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, docking at this scale is currently limited to high-performance computing clusters and their accompanying infrastructure.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1
- **Key numbers:**
  - 3.8 reported value — Here we introduce pyDOCK, a fast Python re-write and wrapper of the UCSF DOCK 3.8 pipeline, enabling molecular docking and scripting at the tens-of-millions compound scale on personal computers. (source: https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1)
  - 10 reported value — To test pyDOCK, we redocked three published campaigns at the 10-, 50-, and 100-million compound scales. (source: https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1)
  - 50 reported value — To test pyDOCK, we redocked three published campaigns at the 10-, 50-, and 100-million compound scales. (source: https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1)
  - 100 reported value — To test pyDOCK, we redocked three published campaigns at the 10-, 50-, and 100-million compound scales. (source: https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1)
  - 28 reported value — Running in the background during normal daily use, the docking screens completed in 28 hours across one Macbook, 3 days on two, and 7 days on three, respectively, recovering almost all previously disc (source: https://www.biorxiv.org/content/10.64898/2026.12.15.774363v1)

## Buildability

- Method family: ligand_property
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (ligand_property)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (ligand_property); +1: practical cues: benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce pyDOCK, a fast Python re-write and wrapper of the UCSF DOCK 3.8 pipeline, enabling molecular docking and scripting at the tens-of-millions compound scale on personal computers.; pyDOCK encompasses all the steps of the DOCK3.8 screening pipeline, reproduces reference DOCK3.8 scores and poses on the DUDE-Z benchmark, and is faster than the original DOCK3.8 binary.; To test pyDOCK, we redocked three published campaigns at the 10-, 50-, and 100-million compound scales.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template ligand_property
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
