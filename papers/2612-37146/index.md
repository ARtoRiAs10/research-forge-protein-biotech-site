# Scalable Supervised Optimal Transport of Gaussian Mixture Models

- Paper: [2612.37146](https://arxiv.org/abs/2612.37146v1)
- Authors: Damin Kühn, Michael T. Schaub
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.3891
- Topics: Single-Cell Analysis, Genomics

## Abstract

Optimal Transport (OT) distances between probability distributions depend critically on the ground metric, which defines the cost of moving mass between observations. In high-dimensional settings, fixed ground metrics like the Euclidean distance can make OT distances reflect task-irrelevant variation rather than low-dimensional class structure, limiting OT in tasks such as classification and clustering. Supervised OT addresses this by learning a parameterized ground metric such that the induced OT distance reflects class structure. However, existing approaches for point clouds scale quadratically to cubically with the number of observations. We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-level problems whose transport costs admit closed forms. We define a learnable Wasserstein-type distance between GMMs whose ground metric is the Generalized Bures-Wasserstein (GBW) distance between Gaussian components, parameterized as a projection of the components into a low-dimensional latent space. For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension. We bound the resulting approximation error by the latent mutual information and the Frobenius norm of the learned map. Regularizing both terms controls this error, and the mutual information term reduces the rotational ambiguity of the latent axes, which supports interpretability. Across synthetic and scRNA-seq benchmarks, our method with the diagonal approximation significantly improves classification and clustering over fixed-metric GMM-based OT and performs competitively with point-cloud baselines at substantially lower OT computation time.

## Summary (pipeline, original wording)

- **Problem:** However, existing approaches for point clouds scale quadratically to cubically with the number of observations.
- **Method:** We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-level problems whose transport costs admit closed forms.
- **Key result:** For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** In high-dimensional settings, fixed ground metrics like the Euclidean distance can make OT distances reflect task-irrelevant variation rather than low-dimensional class structure, limiting OT in tasks such as classification and clustering.
- **Limitations:** However, existing approaches for point clouds scale quadratically to cubically with the number of observations.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37146v1

## Buildability

- Method family: scrna_clustering
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (scrna_clustering); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (scrna_clustering); +1: practical cues: control, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Supervised OT addresses this by learning a parameterized ground metric such that the induced OT distance reflects class structure.; We propose a scalable supervised OT framework for Gaussian Mixture Models (GMMs) that lifts ground metric learning from observations to mixture components, replacing large point-cloud OT problems with smaller component-l; We define a learnable Wasserstein-type distance between GMMs whose ground metric is the Generalized Bures-Wasserstein (GBW) distance between Gaussian components, parameterized as a projection of the components into a low; For additional scalability, we introduce a diagonal approximation of the GBW metric that reduces the cost of comparing component covariances from cubic to linear in the latent dimension.; We bound the resulting approximation error by the latent mutual information and the Frobenius norm of the learned map.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template scrna_clustering
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `scrna_clustering`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-37146/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-37146/index.md#reproduction-report)

```python
"""Synthetic single-cell RNA-seq normalization, variable-gene selection, k-means clustering
and Adjusted Rand Index evaluation. Synthetic data only — educational workflow.
"""
from __future__ import annotations
import numpy as np


def make_counts(n_cells=60, n_genes=30, n_types=3, seed=0):
    rng = np.random.default_rng(seed)
    types = np.repeat(np.arange(n_types), n_cells // n_types)
    if len(types) < n_cells:
        types = np.concatenate([types, [n_types - 1] * (n_cells - len(types))])
    base = rng.gamma(shape=1.5, scale=2.0, size=(n_cells, n_genes))
    markers = [0, 1, 2]
    for c in range(n_cells):
        t = types[c]
        base[c, markers[t] * 5: markers[t] * 5 + 5] += 12.0
    counts = rng.poisson(base).astype(float)
    return counts, types


def normalize_log1p(counts):
    lib = counts.sum(axis=1, keepdims=True)
    lib[lib == 0] = 1.0
    return np.log1p(counts / lib * np.median(lib.sum(axis=1)))


def select_variable_genes(X, n_genes=10):
    var = X.var(axis=0)
    idx = np.argsort(var)[::-1][:n_genes]
    return X[:, idx]


def kmeans(X, k=3, seed=0, iterations=50):
    rng = np.random.default_rng(seed)
    # deterministic k-means++-style init
    centers = [X[rng.integers(len(X))]]
    for _ in range(1, k):
        d = np.min(np.stack([np.sum((X - c) ** 2, axis=1) for c in centers]), axis=0)
        probs = d / d.sum() if d.sum() > 0 else np.ones(len(X)) / len(X)
        centers.append(X[rng.choice(len(X), p=probs)])
    centers = np.array(centers)
    labels = np.zeros(len(X), dtype=int)
    for _ in range(iterations):
        dists = np.stack([np.sum((X - c) ** 2, axis=1) for c in centers], axis=1)
        new_labels = np.argmin(dists, axis=1)
        if np.array_equal(new_labels, labels):
            break
        labels = new_labels
        for j in range(k):
            members = X[labels == j]
            if len(members):
                centers[j] = members.mean(axis=0)
    return labels, centers


def adjusted_rand_index(a, b):
    a = np.asarray(a); b = np.asarray(b)
    n = len(a)
    if n < 2:
        return 1.0
    comb = lambda x: x * (x - 1) / 2.0
    # contingency table
    classes_a = sorted(set(a.tolist())); classes_b = sorted(set(b.tolist()))
    table = np.array([[np.sum((a == ca) & (b == cb)) for cb in classes_b] for ca in classes_a])
    sum_ij = float(np.sum(comb(table)))
    sum_i = float(np.sum(comb(table.sum(axis=1))))
    sum_j = float(np.sum(comb(table.sum(axis=0))))
    total = comb(n)
    expected = sum_i * sum_j / total if total > 0 else 0.0
    max_index = 0.5 * (sum_i + sum_j)
    denom = max_index - expected
    return 1.0 if denom == 0 else (sum_ij - expected) / denom


def pipeline(seed=0):
    counts, types = make_counts(seed=seed)
    X = normalize_log1p(counts)
    X = select_variable_genes(X, 10)
    X = (X - X.mean(axis=0)) / (X.std(axis=0) + 1e-9)
    labels, _centers = kmeans(X, k=3, seed=seed)
    return adjusted_rand_index(types, labels), labels, types
```
