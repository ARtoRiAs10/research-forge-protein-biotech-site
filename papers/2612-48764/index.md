# Beyond AI structure prediction: Resolving ambiguity with an adaptive Bayesian loop of NMR experiments

- Paper: [2612.48764](https://arxiv.org/abs/2612.48764v1)
- Authors: Florin Teleanu, Kushal Seetharam, Haribabu Arthanari, Alexej Jerschow
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.4034
- Topics: Structure Prediction, Molecular Dynamics

## Abstract

Generative models and language-model agents now propose molecular structures directly from one-dimensional NMR spectra. When several candidates showing slightly different connectivity or stereochemistry fit the same spectra, more computation cannot supply the missing evidence. So we ask: What experiment can decide among the candidates in the shortest time? For every candidate, spin-dynamics simulations predict what a certain menu of short selective pulse sequences would show experimentally. The most informative one per spectrometer time is selected and run, and the results update the probability of each candidate by Bayes' rule. To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability. Both simulations and experiments are fast and focused on separating the candidates that remain. Furthermore, every change in confidence traces to a specific signal in a spectrum, thus preserving human interpretability. We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. With the 1H assignment known, the loop found the correct species in 98%, 93%, and 85% of samples, in a median of about 0.7, 2, and 7 min, and a wrong one in at most 0.5%. With the assignment unknown, as is often the case for real samples, it was still correct in 93%, 87%, and 80% and wrong in at most 1.6%. The remaining samples stayed undecided. Importantly, the correct structure must be among the candidates, because the loop can choose from a list but not repair it. Each settled case also leaves a structure with the spectra that decided it, which can feed back into the AI model providing a new training data stream, and a clear strategy for disambiguating and verifying data.

## Summary (pipeline, original wording)

- **Problem:** Generative models and language-model agents now propose molecular structures directly from one-dimensional NMR spectra.
- **Method:** When several candidates showing slightly different connectivity or stereochemistry fit the same spectra, more computation cannot supply the missing evidence.
- **Key result:** To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability.
- **Claimed novelty:** Each settled case also leaves a structure with the spectra that decided it, which can feed back into the AI model providing a new training data stream, and a clear strategy for disambiguating and verifying data.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Both simulations and experiments are fast and focused on separating the candidates that remain.; The remaining samples stayed undecided.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.48764v1
- **Key numbers:**
  - 99 reported value (%) — To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability. (source: https://arxiv.org/abs/2612.48764v1)
  - 1000 reported value — We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. (source: https://arxiv.org/abs/2612.48764v1)
  - 100 reported value — We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. (source: https://arxiv.org/abs/2612.48764v1)
  - 30 reported value — We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30. (source: https://arxiv.org/abs/2612.48764v1)
  - 98 reported value (%) — With the 1H assignment known, the loop found the correct species in 98%, 93%, and 85% of samples, in a median of about 0.7, 2, and 7 min, and a wrong one in at most 0.5%. (source: https://arxiv.org/abs/2612.48764v1)
  - 93 reported value (%) — With the 1H assignment known, the loop found the correct species in 98%, 93%, and 85% of samples, in a median of about 0.7, 2, and 7 min, and a wrong one in at most 0.5%. (source: https://arxiv.org/abs/2612.48764v1)

## Buildability

- Method family: secondary_structure
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (secondary_structure)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (secondary_structure); +1: practical cues: fast, prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: So we ask: What experiment can decide among the candidates in the shortest time?; The most informative one per spectrometer time is selected and run, and the results update the probability of each candidate by Bayes' rule.; To demonstrate this principle, we simulate the chosen experiments and return their outcomes to the loop, which then selects the next experiment and repeats until one structure exceeds 99% probability.; We tested this approach on ten ambiguous outputs of ChefNMR2, with follow-up spectra simulated at single-scan signal-to-noise ratios of 1000, 100, and 30.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template secondary_structure
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `secondary_structure`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-48764/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-48764/index.md#reproduction-report)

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
