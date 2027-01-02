# Antibody language models enable sequence-guided prioritization of antibody candidates from B-cell repertoires

- Paper: [10-64898-2026-12-24-776692](https://www.biorxiv.org/content/10.64898/2026.12.24.776692v1)
- Authors: Hinojosa-Trujillo, D., Loza, M., Cordero-Ortiz, M., Valdez-Hernandez, E., Standley, D. M., Nakai, K., Hernandez, J.
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

High-throughput B-cell receptor sequencing enables the identification of thousands of paired antibody sequences, translating these repertoires into experimentally validated antibody candidates remains a major challenge. Here, we developed an antibody language model-based framework to prioritize candidate antibodies from large-scale B-cell repertoires. Using a dataset of 6,907 paired antibody sequences from 377 publications, annotated according to experimentally reported neutralization of ancestral SARS-CoV-2, we fine-tuned AntiBERTy-based models using either VH+VL sequences or concatenated complementarity-determining regions (CDRs). The CDR-based AntiBERTy-CNN achieved the highest precision (0.763) and Matthews correlation coefficient (0.425), whereas the VH+VL model achieved the highest recall (0.870), F1 score (0.786), and ROC-AUC (0.789). We applied it to an independent repertoire of 22,784 antibody sequences obtained from individuals infected with ancestral SARS-CoV-2 and prioritized 23 candidates for experimental characterization. Among 19 antibodies evaluated, 14 exhibited EC50; values below 5 g/mL against ancestral RBD, while two retained detectable binding to Omicron BA.2 and two showed low binding to the JN.1 variant. These cross-reactive antibodies were identified without incorporating variant-specific binding information into model training. Our findings establish a sequence-based framework for prioritizing antibody candidates from large-scale B-cell repertoires and demonstrate its potential to recover antibodies recognizing antigenic features conserved across viral variants.

## Summary (pipeline, original wording)

_No summary generated._
