# Model-Free Stability Rules in Intermetallics from Simple Geometrical Packing

- Paper: [2612.37287](https://arxiv.org/abs/2612.37287v1)
- Authors: Ye Wen, Daniel Schwalbe-Koda
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3023
- Topics: Thermal Materials

## Abstract

Data-driven searches have proposed millions of stable inorganic crystals, but rarely derive new physical principles to explain trends among proposed structures and properties. Here, we show that a single geometric descriptor, the hard-sphere packing factor, can efficiently propose stable intermetallic compounds without any training data. Across 8,715 binary and ternary d- and f-block intermetallics in the Materials Project, we show that compounds that contract relative to Zen's law tend to lie closer to the convex hull. Using this information, we create packing maps for 920 prototypes to design new structures, showing that about half of the densest candidates lie within 100 meV/atom of the hull. After filtering the candidates for novelty against four major databases and recomputing all convex hulls with density functional theory, we found 485 novel binary and ternary structures that lie below the hull of known phases in chemical systems that have been searched for decades, on par with recent generative models despite fitting no parameters. This work provides a cheap, physically interpretable baseline for judging generative and machine-learned discovery and a physical intuition to crystal structure stability.

## Summary (pipeline, original wording)

- **Problem:** Data-driven searches have proposed millions of stable inorganic crystals, but rarely derive new physical principles to explain trends among proposed structures and properties.
- **Method:** Here, we show that a single geometric descriptor, the hard-sphere packing factor, can efficiently propose stable intermetallic compounds without any training data.
- **Key result:** Across 8,715 binary and ternary d- and f-block intermetallics in the Materials Project, we show that compounds that contract relative to Zen's law tend to lie closer to the convex hull.
- **Claimed novelty:** Data-driven searches have proposed millions of stable inorganic crystals, but rarely derive new physical principles to explain trends among proposed structures and properties.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.37287v1
- **Key numbers:**
  - 715 reported value — Across 8,715 binary and ternary d- and f-block intermetallics in the Materials Project, we show that compounds that contract relative to Zen's law tend to lie closer to the convex hull. (source: https://arxiv.org/abs/2612.37287v1)
  - 920 reported value — Using this information, we create packing maps for 920 prototypes to design new structures, showing that about half of the densest candidates lie within 100 meV/atom of the hull. (source: https://arxiv.org/abs/2612.37287v1)
  - 100 reported value — Using this information, we create packing maps for 920 prototypes to design new structures, showing that about half of the densest candidates lie within 100 meV/atom of the hull. (source: https://arxiv.org/abs/2612.37287v1)
  - 485 reported value — After filtering the candidates for novelty against four major databases and recomputing all convex hulls with density functional theory, we found 485 novel binary and ternary structures that lie below (source: https://arxiv.org/abs/2612.37287v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: efficient, design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we show that a single geometric descriptor, the hard-sphere packing factor, can efficiently propose stable intermetallic compounds without any training data.; Across 8,715 binary and ternary d- and f-block intermetallics in the Materials Project, we show that compounds that contract relative to Zen's law tend to lie closer to the convex hull.; Using this information, we create packing maps for 920 prototypes to design new structures, showing that about half of the densest candidates lie within 100 meV/atom of the hull.; After filtering the candidates for novelty against four major databases and recomputing all convex hulls with density functional theory, we found 485 novel binary and ternary structures that lie below the hull of known p
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-37287/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-37287/index.md#reproduction-report)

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
