# Improving VAE based molecular representations for compound property prediction

- Paper: [2201.04929](https://arxiv.org/abs/2201.04929v3)
- Authors: A. Tevosyan, L. Khondkaryan, H. Khachatrian, G. Tadevosyan, L. Apresyan, N. Babayan, H. Stopper, Z. Navoyan
- Published: 2022-01-13 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #7 · Score: 0.0559
- Topics: Superconductors

## Abstract

Collecting labeled data for many important tasks in chemoinformatics is time consuming and requires expensive experiments. In recent years, machine learning has been used to learn rich representations of molecules using large scale unlabeled molecular datasets and transfer the knowledge to solve the more challenging tasks with limited datasets. Variational autoencoders are one of the tools that have been proposed to perform the transfer for both chemical property prediction and molecular generation tasks. In this work we propose a simple method to improve chemical property prediction performance of machine learning models by incorporating additional information on correlated molecular descriptors in the representations learned by variational autoencoders. We verify the method on three property prediction asks. We explore the impact of the number of incorporated descriptors, correlation between the descriptors and the target properties, sizes of the datasets etc. Finally, we show the relation between the performance of property prediction models and the distance between property prediction dataset and the larger unlabeled dataset in the representation space.

## Summary (pipeline, original wording)

- **Problem:** Collecting labeled data for many important tasks in chemoinformatics is time consuming and requires expensive experiments.
- **Method:** In this work we propose a simple method to improve chemical property prediction performance of machine learning models by incorporating additional information on correlated molecular descriptors in the representations learned by variational autoencoders.
- **Key result:** In this work we propose a simple method to improve chemical property prediction performance of machine learning models by incorporating additional information on correlated molecular descriptors in the representations learned by variational autoencoders.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2201.04929v3

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work we propose a simple method to improve chemical property prediction performance of machine learning models by incorporating additional information on correlated molecular descriptors in the representations le; We verify the method on three property prediction asks.; We explore the impact of the number of incorporated descriptors, correlation between the descriptors and the target properties, sizes of the datasets etc.; Finally, we show the relation between the performance of property prediction models and the distance between property prediction dataset and the larger unlabeled dataset in the representation space.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2201-04929/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2201-04929/index.md#reproduction-report)

```python
"""Composition-descriptor ridge predictor for a Materials-Project-style synthetic dataset.
Synthetic data only — educational prototype; verify on real Materials Project data before research use.
"""
from __future__ import annotations
import numpy as np

ELEMENTS = ["Li", "O", "Fe", "P", "Co"]
WEIGHTS = np.array([-1.8, -1.2, -0.5, -1.5, -0.9])


def make_dataset(n=160, seed=0):
    """Random compositions (fractions sum to 1) and synthetic formation energy."""
    rng = np.random.default_rng(seed)
    raw = rng.dirichlet(np.ones(len(ELEMENTS)), size=n)
    # toy nonlinear target: linear mixing plus interaction term and noise
    target = raw @ WEIGHTS + 0.8 * raw[:, 0] * raw[:, 1] + rng.normal(0, 0.05, n)
    return raw, target


def features(fractions):
    f = np.asarray(fractions, dtype=float)
    if f.ndim == 1:
        f = f[None, :]
    # include fractions and pairwise products
    products = []
    for i in range(f.shape[1]):
        for j in range(i + 1, f.shape[1]):
            products.append((f[:, i] * f[:, j])[:, None])
    return np.hstack([f] + products)


def fit_ridge(X, y, lam=1e-3):
    Xb = np.column_stack([X, np.ones(len(X))])
    reg = np.eye(Xb.shape[1]) * lam; reg[-1, -1] = 0.0
    return np.linalg.solve(Xb.T @ Xb + reg, Xb.T @ np.asarray(y))


def predict(coeffs, X):
    return np.column_stack([X, np.ones(len(X))]) @ coeffs


def r_squared(y_true, y_pred):
    ss_res = float(np.sum((np.asarray(y_true) - np.asarray(y_pred)) ** 2))
    ss_tot = float(np.sum((np.asarray(y_true) - np.mean(y_true)) ** 2))
    return 1.0 - ss_res / max(ss_tot, 1e-12)
```
