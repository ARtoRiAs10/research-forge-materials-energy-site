# Development of Ab-initio Bond-Order Force Field for Molecular Dynamics Simulations of Antimonene Polymorphs Using Reinforcement Learning

- Paper: [2612.38284](https://arxiv.org/abs/2612.38284v1)
- Authors: Partha Sarathi Dutta, Aditya Koneru, Adil Muhammed, Sukriti Manna, Henry Chan, Troy Loeffler, Kiran Sasikumar, Subramanian KRS Sankaranarayanan
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #47 · Score: 0.3054
- Topics: ML Interatomic Potentials, Thermal Materials, Composites

## Abstract

Antimonene, a 2D allotrope of antimony has gained popularity as a 2D material for its ideal bandgap, good stability, high carrier mobility, and strong spin-orbit coupling. Understanding the structure and dynamics of antimonene polymorphs is of broad interest for diverse applications, including sensing, optoelectronics and energy storage. But despite the potential applications, there is scarcity of interatomic potentials to describe its nanoscale interactions and simulate its behavior in molecular dynamics (MD) studies. Here, in this study, we employed a hierarchical multi-reward reinforcement learning approach based on continuous action Monte Carlo tree search (c-MCTS) to find the optimal Tersoff potential parameters for modeling antimonene. These parameters were fitted to an ab-intio derived training data set comprising of crystal lattice structure, cohesive energy, equation of state, elastic constants, and phonon dispersion curves of two polymorphs of antimonene: $β$-antimonene and $α$-antimonene, which served as the training dataset. The performance of our potentials was evaluated by predicting the thermal conductivity and its temperature dependence, with comparisons made to reference DFT calculations to assess their accuracy. We also conducted mechanical fracture simulations along the armchair (AC) and zigzag (ZZ) directions, analyzing the temperature-dependent variations in fracture behavior. Using our c-MCTS workflow, we identify two best performing Tersoff potential candidates and perform a detailed analysis of their pairwise interactions, angular terms, and bond order terms to understand the differences in their performance and property predictions. This study establishes a foundation for reliable interatomic potentials for antimonene, facilitating the simulation of its various mechanical and thermal applications.

## Summary (pipeline, original wording)

- **Problem:** Antimonene, a 2D allotrope of antimony has gained popularity as a 2D material for its ideal bandgap, good stability, high carrier mobility, and strong spin-orbit coupling.
- **Method:** Understanding the structure and dynamics of antimonene polymorphs is of broad interest for diverse applications, including sensing, optoelectronics and energy storage.
- **Key result:** Antimonene, a 2D allotrope of antimony has gained popularity as a 2D material for its ideal bandgap, good stability, high carrier mobility, and strong spin-orbit coupling.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $-antimonene and$
- **Source:** https://arxiv.org/abs/2612.38284v1

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: application, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, in this study, we employed a hierarchical multi-reward reinforcement learning approach based on continuous action Monte Carlo tree search (c-MCTS) to find the optimal Tersoff potential parameters for modeling antim; The performance of our potentials was evaluated by predicting the thermal conductivity and its temperature dependence, with comparisons made to reference DFT calculations to assess their accuracy.; We also conducted mechanical fracture simulations along the armchair (AC) and zigzag (ZZ) directions, analyzing the temperature-dependent variations in fracture behavior.; Using our c-MCTS workflow, we identify two best performing Tersoff potential candidates and perform a detailed analysis of their pairwise interactions, angular terms, and bond order terms to understand the differences in
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-38284/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-38284/index.md#reproduction-report)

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
