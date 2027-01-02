# What Does Domain Knowledge Add to a Small Protein Language Model?

- Paper: [2612.39698](https://arxiv.org/abs/2612.39698v1)
- Authors: Ramayanam Naga Achyuth, Hitaeshi Sehgal, Tirtharaj Dash, Nilanjana Maji
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.3921
- Topics: Protein Language Models, Structure Prediction

## Abstract

Protein language models (pLMs) learn from sequences alone, while much of what is known about proteins is held in curated resources such as the Gene Ontology (GO) and UniProt. Adding such knowledge is common; what it adds is often unclear. We give a formal account that separates knowledge computed from the sequence, knowledge from independent evidence and knowledge that shares its source with the labels, and that predicts a different pattern of gains for each. We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus soluble localisation, enzyme commission (EC) numbers, protein abundance and secondary structure). With ESM-2, no source gave a gain larger than the variation between random seeds on EC numbers, abundance or secondary structure, and GO did not help localisation. On EC numbers the same GO branch multiplied the k-mer encoder's area under the precision-recall curve by 3.6, yet left it far below ESM-2. On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. Removing the curated subcellular location, the field the labels were derived from, and keeping every other input took ESM-2 to 91.8, below the sequence-only model, and the k-mer encoder to 87.7, still 9.4 points above sequence alone, a gain from inputs we did not remove one at a time. An untrained rule on one UniProt annotation reached 91.3% accuracy, against 92.5% for sequence alone. What knowledge adds therefore depends on its provenance and on what the encoder can already compute. We recommend knowledge-only baselines, removal of label-derived fields and a statement of provenance for every input.

## Summary (pipeline, original wording)

- **Problem:** Protein language models (pLMs) learn from sequences alone, while much of what is known about proteins is held in curated resources such as the Gene Ontology (GO) and UniProt.
- **Method:** Adding such knowledge is common; what it adds is often unclear.
- **Key result:** We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus soluble localisation, enzyme commission (EC) numbers, protein abundance and secondary structure).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39698v1
- **Key numbers:**
  - 8 reported value (M) — We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus  (source: https://arxiv.org/abs/2612.39698v1)
  - 3.6 reported value — On EC numbers the same GO branch multiplied the k-mer encoder's area under the precision-recall curve by 3.6, yet left it far below ESM-2. (source: https://arxiv.org/abs/2612.39698v1)
  - 92.5 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)
  - 96.9 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)
  - 78.3 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)
  - 98.8 reported value — On localisation, UniProt features raised the weighted F1 score from 92.5 to 96.9 with ESM-2 and from 78.3 to 98.8 with the k-mer encoder. (source: https://arxiv.org/abs/2612.39698v1)

## Buildability

- Method family: sequence_embedding_property
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (sequence_embedding_property)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (sequence_embedding_property)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We give a formal account that separates knowledge computed from the sequence, knowledge from independent evidence and knowledge that shares its source with the labels, and that predicts a different pattern of gains for e; We tested these patterns on ESM-2 (8M parameters) and a k-mer encoder, with three knowledge sources (a GO graph, UniProt sequence features and biophysical descriptors) and four tasks (membrane versus soluble localisation; On EC numbers the same GO branch multiplied the k-mer encoder's area under the precision-recall curve by 3.6, yet left it far below ESM-2.; Removing the curated subcellular location, the field the labels were derived from, and keeping every other input took ESM-2 to 91.8, below the sequence-only model, and the k-mer encoder to 87.7, still 9.4 points above se; We recommend knowledge-only baselines, removal of label-derived fields and a statement of provenance for every input.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template sequence_embedding_property
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `sequence_embedding_property`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-39698/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-39698/index.md#reproduction-report)

```python
"""k-mer protein sequence embeddings + ridge property predictor with split-by-sequence-identity.
Synthetic data only — BIOSAFETY: educational prototype, no pathogen/toxin/virulence work.
"""
from __future__ import annotations
import hashlib
import numpy as np

ALPHABET = "ACDEFGHIKLMNPQRSTVWY"
AA_WEIGHT = {"C": 1.5, "W": 1.0, "K": 0.5, "H": 0.4, "M": 0.3}


def make_sequences(n_families=16, variants=5, length=12, seed=0):
    """Return (sequences, property, family_ids) with family-clustered sequence variants."""
    rng = np.random.default_rng(seed)
    seqs, props, fams = [], [], []
    for fam in range(n_families):
        template = list(rng.choice(list(ALPHABET), size=length))
        for _ in range(variants):
            s = template.copy()
            for pos in rng.choice(length, size=max(1, length // 4), replace=False):
                s[pos] = rng.choice(list(ALPHABET))
            seq = "".join(s)
            seqs.append(seq)
            props.append(sum(AA_WEIGHT.get(ch, 0.0) for ch in seq) + rng.normal(0, 0.15))
            fams.append(fam)
    return seqs, np.array(props), np.array(fams)


def sequence_identity(a, b):
    """Positional identity fraction between equal-length sequences."""
    if len(a) != len(b) or not a:
        return 0.0
    return sum(x == y for x, y in zip(a, b, strict=True)) / len(a)


def max_identity_between(seqs_a, seqs_b):
    if not len(seqs_a) or not len(seqs_b):
        return 0.0
    return max(sequence_identity(a, b) for a in seqs_a for b in seqs_b)


def split_by_identity(seqs, fams, n_test_families=3):
    """Split by family (sequence identity groups) to prevent leakage."""
    uniq = sorted(set(map(int, fams)))
    test_f = set(uniq[:n_test_families])
    tr = np.array([i for i, f in enumerate(fams) if int(f) not in test_f])
    te = np.array([i for i, f in enumerate(fams) if int(f) in test_f])
    return tr, te


def kmer_embed(seq, k=2, dim=128):
    """Hashed k-mer count vector: explicit unigram counts (20 dims) + hashed bigrams."""
    vec = np.zeros(dim)
    for ch in seq:
        if ch in ALPHABET:
            vec[ALPHABET.index(ch)] += 1.0
    for i in range(len(seq) - k + 1):
        kmer = seq[i:i+k]
        h = int.from_bytes(hashlib.blake2b(kmer.encode(), digest_size=4).digest(), "big")
        vec[20 + (h % (dim - 20))] += 1.0
    return vec


def featurize(seqs):
    return np.vstack([kmer_embed(s) for s in seqs])


def fit_ridge(X, y, lam=1.0):
    Xb = np.column_stack([X, np.ones(len(X))])
    reg = np.eye(Xb.shape[1]) * lam
    reg[-1, -1] = 0.0
    return np.linalg.solve(Xb.T @ Xb + reg, Xb.T @ np.asarray(y))


def predict(coeffs, X):
    Xb = np.column_stack([X, np.ones(len(X))])
    return Xb @ coeffs


def r_squared(y_true, y_pred):
    ss_res = float(np.sum((np.asarray(y_true) - np.asarray(y_pred)) ** 2))
    ss_tot = float(np.sum((np.asarray(y_true) - np.mean(y_true)) ** 2))
    return 1.0 - ss_res / max(ss_tot, 1e-12)
```
