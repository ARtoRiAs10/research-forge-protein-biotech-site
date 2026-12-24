# RFviewJS: an all-in-one library for RNA secondary structure interactive drawing with chemical probing and covariation annotations

- Paper: [10-64898-2026-12-15-773945](https://www.biorxiv.org/content/10.64898/2026.12.15.773945v1)
- Authors: Incarnato, D., Rivas, E.
- Published: 2026-12-19 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3954
- Topics: Genomics, Structure Prediction

## Abstract

RNA secondary structure visualization is essential for analyzing and communicating structural RNA biology. Existing tools are often limited in their capabilities, such as support for covariation data and large alignment files, and generally do not provide easy and customizable web visualization. Here we introduce RFviewJS, a self-contained, zero-dependency JavaScript library capable of rendering interactive RNA secondary structures with support for multiple file formats (dot-bracket, CT and Stockholm), chemical probing reactivity data, consensus structure from multiple sequence alignments, base-pair and helix-level covariation annotation, pseudoknot rendering, RNA 3D motif annotation, animated transitions between alternative secondary structures for the same RNA, and direct fetching of Rfam family alignments. The best drawing layout that minimizes helix overlaps is automatically selected between the Radiate, Extended Radiate, and NAView algorithms, besides the possibility of further adjusting structures by manual helix rotation. The library is provided both as a single JavaScript file that can be easily embedded in web pages, with layout control via CSS, and as a standalone Electron application for all major operating systems (Windows, Linux and macOS). RFviewJS is freely available under the MIT license at https://rfview.incarnatolab.com and https://github.com/dincarnato/rfviewjs.

## Summary (pipeline, original wording)

- **Problem:** RNA secondary structure visualization is essential for analyzing and communicating structural RNA biology.
- **Method:** Here we introduce RFviewJS, a self-contained, zero-dependency JavaScript library capable of rendering interactive RNA secondary structures with support for multiple file formats (dot-bracket, CT and Stockholm), chemical probing reactivity data, consensus structure from multiple sequence alignments, base-pair and helix-level covariation annotation, pseudoknot rendering, RNA 3D motif annotation, animated transitions between alternative secondary structures for the same RNA, and direct fetching of Rfam family alignments.
- **Key result:** Here we introduce RFviewJS, a self-contained, zero-dependency JavaScript library capable of rendering interactive RNA secondary structures with support for multiple file formats (dot-bracket, CT and Stockholm), chemical probing reactivity data, consensus structure from multiple sequence alignments, base-pair and helix-level covariation annotation, pseudoknot rendering, RNA 3D motif annotation, animated transitions between alternative secondary structures for the same RNA, and direct fetching of Rfam family alignments.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://www.biorxiv.org/content/10.64898/2026.12.15.773945v1

## Buildability

- Method family: secondary_structure
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (secondary_structure); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (secondary_structure); +1: practical cues: control, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce RFviewJS, a self-contained, zero-dependency JavaScript library capable of rendering interactive RNA secondary structures with support for multiple file formats (dot-bracket, CT and Stockholm), chemical ; The best drawing layout that minimizes helix overlaps is automatically selected between the Radiate, Extended Radiate, and NAView algorithms, besides the possibility of further adjusting structures by manual helix rotati
- Inputs: paper abstract and metadata; toy/synthetic inputs per template secondary_structure
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `secondary_structure`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/10-64898-2026-12-15-773945/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/10-64898-2026-12-15-773945/index.md#reproduction-report)

```python
"""Windowed secondary-structure (H/E/C) classifier on synthetic sequences with
split-by-sequence-identity. Synthetic data only — BIOSAFETY: educational prototype.
"""
from __future__ import annotations
import numpy as np

GROUPS = {
    "hydrophobic": set("AVILMFWY"),
    "polar": set("STNQ"),
    "charged": set("DEKRH"),
    "turn": set("GPC"),
}
LABELS = ["H", "E", "C"]


def make_sequences(n_families=16, variants=5, segments=3, seg_len=6, seed=0):
    """Generate synthetic sequences labeled H/E/C by segment; returns (seqs, labels, fams)."""
    rng = np.random.default_rng(seed)
    seqs, labels, fams = [], [], []
    for fam in range(n_families):
        template_seq, template_lab = [], []
        for _ in range(segments):
            lab = LABELS[fam % 3]
            if lab == "H":
                pool = list("AALMKE")
            elif lab == "E":
                pool = list("VVIIYY")
            else:
                pool = list("GGPPSN")
            template_seq.append("".join(rng.choice(pool, size=seg_len)))
            template_lab.extend([lab] * seg_len)
        for _ in range(variants):
            s = list("".join(template_seq))
            for pos in rng.choice(len(s), size=max(1, len(s) // 6), replace=False):
                s[pos] = rng.choice(list("ACDEFGHIKLMNPQRSTVWY"))
            seqs.append("".join(s))
            labels.append(list(template_lab))
            fams.append(fam)
    return seqs, labels, np.array(fams)


def sequence_identity(a, b):
    return sum(x == y for x, y in zip(a, b, strict=True)) / max(1, len(a))


def max_identity_between(seqs_a, seqs_b):
    return max((sequence_identity(a, b) for a in seqs_a for b in seqs_b), default=0.0)


def split_by_identity(seqs, fams, n_test_families=3):
    uniq = sorted(set(map(int, fams)))
    test_f = set(uniq[:n_test_families])
    tr = np.array([i for i, f in enumerate(fams) if int(f) not in test_f])
    te = np.array([i for i, f in enumerate(fams) if int(f) in test_f])
    return tr, te


def window_features(seq, window=5):
    pad = window // 2
    padded = "G" * pad + seq + "G" * pad
    feats, labs = [], []
    for i in range(len(seq)):
        w = padded[i:i + window]
        feats.append([sum(ch in g for ch in w) / window for g in GROUPS.values()])
    return np.array(feats), labs


def featurize(seqs, labels):
    X, y = [], []
    for s, labs in zip(seqs, labels, strict=True):
        f, _ = window_features(s)
        X.append(f)
        y.extend(labs)
    return np.vstack(X), np.array(y)


class NearestCentroid:
    def fit(self, X, y):
        self.classes_ = sorted(set(y))
        self.centroids_ = {c: X[y == c].mean(axis=0) for c in self.classes_}
        return self

    def predict(self, X):
        dists = np.stack([np.linalg.norm(X - self.centroids_[c], axis=1) for c in self.classes_], axis=1)
        return np.array(self.classes_)[np.argmin(dists, axis=1)]


def accuracy(y_true, y_pred):
    return float(np.mean(np.asarray(y_true) == np.asarray(y_pred)))
```
