# Program Search Optimizes the Evaluator: Benchmark Scores Must Be Proper Before They Serve as Rewards

- Paper: [2612.35195](https://arxiv.org/abs/2612.35195v1)
- Authors: Xuanrui Huang
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3998
- Topics: Single-Cell Analysis, Genomics

## Abstract

LLM-guided program search, such as FunSearch and AlphaEvolve, automates the search for new methods: it queries an automated evaluator thousands of times and reports gains over expert methods on scientific benchmarks. A benchmark score designed as a measure for comparing a few human-designed methods thereby becomes the optimization target; being fixed, public and computed on held-out data, it is trusted as a reward, but nothing ensures that it is proper, that is, optimized at the truth. In single-cell RNA-seq denoising, for example, the Open Problems benchmark's primary metric omits the depth rescaling that molecular cross-validation, the method it rests on, requires; we prove that its optimum is the truth shrunk toward zero, and derive two proper criteria, one of which restores the rescaling. Several systems' reported gains are mostly this shrinkage and reverse under these criteria and against downsampled ground truth; changing only the reward, the same searches, parametric and LLM-guided, find programs closer to the truth, and on a benchmark with a proper score, higher-scoring programs are closer to the truth. Two other tasks on the platform also score other outputs above the truth: in batch integration, the program found by The Station mostly beats ComBat on the platform score and is further from the truth wherever it does; in cell-cell communication, a constant beats every method. Under strong optimization, what search finds is set by the score's optimum. We give four checks, none of which requires search or a solution to the task, that show whether a benchmark score rewards something other than the truth; a scientific benchmark should pass them before it serves as a reward.

## Summary (pipeline, original wording)

- **Problem:** In single-cell RNA-seq denoising, for example, the Open Problems benchmark's primary metric omits the depth rescaling that molecular cross-validation, the method it rests on, requires; we prove that its optimum is the truth shrunk toward zero, and derive two proper criteria, one of which restores the rescaling.
- **Method:** A benchmark score designed as a measure for comparing a few human-designed methods thereby becomes the optimization target; being fixed, public and computed on held-out data, it is trusted as a reward, but nothing ensures that it is proper, that is, optimized at the truth.
- **Key result:** We give four checks, none of which requires search or a solution to the task, that show whether a benchmark score rewards something other than the truth; a scientific benchmark should pass them before it serves as a reward.
- **Claimed novelty:** LLM-guided program search, such as FunSearch and AlphaEvolve, automates the search for new methods: it queries an automated evaluator thousands of times and reports gains over expert methods on scientific benchmarks.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35195v1

## Buildability

- Method family: scrna_clustering
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (scrna_clustering); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (scrna_clustering); +1: practical cues: design, optimization, benchmark
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: A benchmark score designed as a measure for comparing a few human-designed methods thereby becomes the optimization target; being fixed, public and computed on held-out data, it is trusted as a reward, but nothing ensure; In single-cell RNA-seq denoising, for example, the Open Problems benchmark's primary metric omits the depth rescaling that molecular cross-validation, the method it rests on, requires; we prove that its optimum is the tr; Two other tasks on the platform also score other outputs above the truth: in batch integration, the program found by The Station mostly beats ComBat on the platform score and is further from the truth wherever it does; i; Under strong optimization, what search finds is set by the score's optimum.; We give four checks, none of which requires search or a solution to the task, that show whether a benchmark score rewards something other than the truth; a scientific benchmark should pass them before it serves as a rewa
- Inputs: paper abstract and metadata; toy/synthetic inputs per template scrna_clustering
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `scrna_clustering`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-protein-biotech-site/prototypes/2612-35195/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-protein-biotech-site/prototypes/2612-35195/index.md#reproduction-report)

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
