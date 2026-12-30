# How Training Labels and Physical Descriptors Shape Predictions of Superconducting Transition Temperatures

- Paper: [2612.47067](https://arxiv.org/abs/2612.47067v1)
- Authors: Akilan Ramasamy, Leonardo Matone, Jorge Vega Bazantes, Huibo Cao, Daniel B. Straus, Aron Culotta, Jianwei Sun, Ruiqi Zhang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3454
- Topics: Superconductors

## Abstract

Predicting the superconducting transition temperature Tc with machine learning is a central topic in condensed-matter physics and materials science. Two limitations are the reliability of experimental training labels and how materials are represented. We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported. We resolve 3,236 of 3,966 such entries. In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, including three graph neural networks. We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magnetism, and the density of states at the Fermi level. We estimate the latter from available Materials Project data for the parent without new first-principles calculations. With curated labels, composition plus PIMES gives the lowest error among the three XGBoost representations at every training size tested. Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. These results demonstrate the importance of reliable experimental labels and compact physics-informed descriptors for predicting Tc

## Summary (pipeline, original wording)

- **Problem:** Predicting the superconducting transition temperature Tc with machine learning is a central topic in condensed-matter physics and materials science.
- **Method:** Two limitations are the reliability of experimental training labels and how materials are represented.
- **Key result:** We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported.
- **Claimed novelty:** We estimate the latter from available Materials Project data for the parent without new first-principles calculations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Two limitations are the reliability of experimental training labels and how materials are represented.
- **Datasets:** SuperCon-derived
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47067v1
- **Key numbers:**
  - 236 reported value — We resolve 3,236 of 3,966 such entries. (source: https://arxiv.org/abs/2612.47067v1)
  - 966 reported value — We resolve 3,236 of 3,966 such entries. (source: https://arxiv.org/abs/2612.47067v1)
  - 935 reported value — In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, in (source: https://arxiv.org/abs/2612.47067v1)
  - 51 reported value — We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magne (source: https://arxiv.org/abs/2612.47067v1)
  - 1.4 reported value — Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. (source: https://arxiv.org/abs/2612.47067v1)
  - 8.5 reported value (%) — Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models. (source: https://arxiv.org/abs/2612.47067v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We audit a widely used SuperCon-derived dataset, where Tc = 0 can mean either that no transition was observed down to the experimental limit or that no Tc was reported.; We resolve 3,236 of 3,966 such entries.; In cross-validation grouped by chemical system on the same 7,935 verified compounds, label curation lowers mean squared logarithmic error by about a third across three feature sets and five models, including three graph ; We also develop 51 physics-informed magnetic, electronic, and structural (PIMES) features encoding carrier doping relative to the undoped parent, active-site geometry, magnetic impurities, local magnetism, and the densit; We estimate the latter from available Materials Project data for the parent without new first-principles calculations.; Adding PIMES lowers mean test error by 1.4-8.5% across two tree ensembles and three graph neural networks, including pretrained models.
- Inputs: paper abstract and metadata; dataset: SuperCon-derived; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-47067/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-47067/index.md#reproduction-report)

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
