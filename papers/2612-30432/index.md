# Machine learning interatomic potentials for electrochemistry: Merging GRACE with ACKS2 charge equilibration

- Paper: [2612.30432](https://arxiv.org/abs/2612.30432v1)
- Authors: Linus C. Erhard, Johannes Schörghuber, Liangzhao Huang, Yury Lysogorskiy, Aleix Comas-Vives, Ralf Drautz, Georg K. H. Madsen
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.3227
- Topics: ML Interatomic Potentials, Superconductors, Composites

## Abstract

Simulating electrified systems on the required length and time scales to match experimental observations is a central challenge in atomistic modeling. Machine learning potentials are in principle able to reach these time scales; however, they typically fail to include the required physics in the form of charge transfer, long-range interactions, and different electrochemical potentials. In this work, we connect the graph atomic cluster expansion (GRACE) machine learning interatomic potential scheme with atom-condensed Kohn--Sham density functional theory approximated to second order (ACKS2), an advanced charge equilibration scheme. We train the model on density functional theory (DFT) calculations with fixed atom-centered external potentials, which can probe the electronic response of both metals and insulators. We show that the model is able to appropriately differentiate between metallic and dielectric response. Finally, we apply this model to two systems, electrified copper--water interfaces and solvated iron ions in water. In molecular dynamics simulations of a water film between two copper electrodes held at a fixed voltage, the model reproduces the characteristic response of the water in contact with the electrodes, which turns its hydrogen atoms toward the negative electrode and chemisorbs on the positive one. Moreover, since the model takes oxidation states as input, it provides separate diabatic potential energy surfaces for $\mathrm{Fe}^{2+}$ and $\mathrm{Fe}^{3+}$, which allows us to calculate the reorganization energy of the $\mathrm{Fe}^{2+}$/$\mathrm{Fe}^{3+}$ self-exchange reaction.

## Summary (pipeline, original wording)

- **Problem:** Simulating electrified systems on the required length and time scales to match experimental observations is a central challenge in atomistic modeling.
- **Method:** We train the model on density functional theory (DFT) calculations with fixed atom-centered external potentials, which can probe the electronic response of both metals and insulators.
- **Key result:** In this work, we connect the graph atomic cluster expansion (GRACE) machine learning interatomic potential scheme with atom-condensed Kohn--Sham density functional theory approximated to second order (ACKS2), an advanced charge equilibration scheme.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Machine learning potentials are in principle able to reach these time scales; however, they typically fail to include the required physics in the form of charge transfer, long-range interactions, and different electrochemical potentials.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{Fe}^{2+}$; $\mathrm{Fe}^{3+}$; $\mathrm{Fe}^{2+}$
- **Source:** https://arxiv.org/abs/2612.30432v1

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (property_predictor)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we connect the graph atomic cluster expansion (GRACE) machine learning interatomic potential scheme with atom-condensed Kohn--Sham density functional theory approximated to second order (ACKS2), an advanced; We train the model on density functional theory (DFT) calculations with fixed atom-centered external potentials, which can probe the electronic response of both metals and insulators.; We show that the model is able to appropriately differentiate between metallic and dielectric response.; Finally, we apply this model to two systems, electrified copper--water interfaces and solvated iron ions in water.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-30432/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-30432/index.md#reproduction-report)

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
