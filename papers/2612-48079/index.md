# How important are the numerical settings? Comparison of modern meta-GGAs for band gap, lattice constant and molecule energies under the same protocol

- Paper: [2612.48079](https://arxiv.org/abs/2612.48079v1)
- Authors: Veysel Çelik
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3115
- Topics: Batteries

## Abstract

Modern meta-GGAs such as bn-r2SCAN, r2SCAN+, and LAK approach hybrid functionals in band gaps, yet published benchmarks often mix results from different codes and pseudopotentials. We implement and validate five modern meta-GGAs in libxc (adding bn-r2SCAN and r2SCAN+ for the first time) and evaluate them within a single controlled protocol for solids (VASP/PAW) and molecules (PySCF). (i) Using identical functionals, geometries, and k-meshes, norm-conserving plane-wave calculations underestimate band gaps by 0.15--0.30 eV on average, and up to 0.8 eV for semicore d states, compared to PAW. This discrepancy grows with iso-orbital dependence (absent in PBE), while nonlinear core corrections (NLCC) degrade energies and stresses. Consistently incorporating the core kinetic energy density reduces this gap deviation to 0.02 eV (r2SCAN) and 0.06 eV (LAK) in sp-bonded solids, showing that numerical spread can rival the functional differences being ranked. (ii) Under this unified protocol, no functional simultaneously optimizes band gaps, lattice constants, and molecular energies: LAK and r2SCAN+ excel at gaps and molecules but more than double the lattice-constant error of r2SCAN, whereas r2SCAN excels at lattice constants and molecules at the expense of band gaps. (iii) We introduce a new r2SCAN-type functional family (D3S) to map this trade-off and derive a stability criterion, $\min(1+v_τ) \ge 0$, explaining SCF collapse in single-orbital two-electron densities for strongly ultra-nonlocal meta-GGAs. In a three-objective optimization including molecules, the Pareto front lies close to bn-r2SCAN: top candidates maintain bn-r2SCAN-level gaps while reducing atomization errors by 0.7 kcal/mol and trailing by only 0.1% in lattice constants, indicating a fundamental limit within this functional form.

## Summary (pipeline, original wording)

- **Problem:** Modern meta-GGAs such as bn-r2SCAN, r2SCAN+, and LAK approach hybrid functionals in band gaps, yet published benchmarks often mix results from different codes and pseudopotentials.
- **Method:** (iii) We introduce a new r2SCAN-type functional family (D3S) to map this trade-off and derive a stability criterion, $\min(1+v_τ) \ge 0$, explaining SCF collapse in single-orbital two-electron densities for strongly ultra-nonlocal meta-GGAs.
- **Key result:** Modern meta-GGAs such as bn-r2SCAN, r2SCAN+, and LAK approach hybrid functionals in band gaps, yet published benchmarks often mix results from different codes and pseudopotentials.
- **Claimed novelty:** We implement and validate five modern meta-GGAs in libxc (adding bn-r2SCAN and r2SCAN+ for the first time) and evaluate them within a single controlled protocol for solids (VASP/PAW) and molecules (PySCF).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\min(1+v_τ) \ge 0$
- **Source:** https://arxiv.org/abs/2612.48079v1
- **Key numbers:**
  - 0.15 reported value — (i) Using identical functionals, geometries, and k-meshes, norm-conserving plane-wave calculations underestimate band gaps by 0.15--0.30 eV on average, and up to 0.8 eV for semicore d states, compared (source: https://arxiv.org/abs/2612.48079v1)
  - 0.3 reported value — (i) Using identical functionals, geometries, and k-meshes, norm-conserving plane-wave calculations underestimate band gaps by 0.15--0.30 eV on average, and up to 0.8 eV for semicore d states, compared (source: https://arxiv.org/abs/2612.48079v1)
  - 0.8 reported value — (i) Using identical functionals, geometries, and k-meshes, norm-conserving plane-wave calculations underestimate band gaps by 0.15--0.30 eV on average, and up to 0.8 eV for semicore d states, compared (source: https://arxiv.org/abs/2612.48079v1)
  - 0.02 reported value — Consistently incorporating the core kinetic energy density reduces this gap deviation to 0.02 eV (r2SCAN) and 0.06 eV (LAK) in sp-bonded solids, showing that numerical spread can rival the functional  (source: https://arxiv.org/abs/2612.48079v1)
  - 0.06 reported value — Consistently incorporating the core kinetic energy density reduces this gap deviation to 0.02 eV (r2SCAN) and 0.06 eV (LAK) in sp-bonded solids, showing that numerical spread can rival the functional  (source: https://arxiv.org/abs/2612.48079v1)
  - 0.7 reported value — In a three-objective optimization including molecules, the Pareto front lies close to bn-r2SCAN: top candidates maintain bn-r2SCAN-level gaps while reducing atomization errors by 0.7 kcal/mol and trai (source: https://arxiv.org/abs/2612.48079v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: control, optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We implement and validate five modern meta-GGAs in libxc (adding bn-r2SCAN and r2SCAN+ for the first time) and evaluate them within a single controlled protocol for solids (VASP/PAW) and molecules (PySCF).; (i) Using identical functionals, geometries, and k-meshes, norm-conserving plane-wave calculations underestimate band gaps by 0.15--0.30 eV on average, and up to 0.8 eV for semicore d states, compared to PAW.; (iii) We introduce a new r2SCAN-type functional family (D3S) to map this trade-off and derive a stability criterion, $\min(1+v_τ) \ge 0$, explaining SCF collapse in single-orbital two-electron densities for strongly ultr; In a three-objective optimization including molecules, the Pareto front lies close to bn-r2SCAN: top candidates maintain bn-r2SCAN-level gaps while reducing atomization errors by 0.7 kcal/mol and trailing by only 0.1% in
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-48079/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-48079/index.md#reproduction-report)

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
