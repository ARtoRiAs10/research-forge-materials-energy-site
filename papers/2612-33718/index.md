# Optoelectronic and photovoltaic properties of lead-free Ca$_{3}$BiBr$_{3}$ halide perovskite under strain: a DFT and SCAPS-1D study

- Paper: [2612.33718](https://arxiv.org/abs/2612.33718v1)
- Authors: Parmith Utsho, Manik Ibrahim, Purbita Mahalder
- Published: 2026-12-20 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3109
- Topics: Solar/PV, Composites, ML Interatomic Potentials

## Abstract

Lead-free inorganic halide perovskites are attracting growing interest as solar absorbers. Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cubic lead-free halide perovskite Ca$_{3}$BiBr$_{3}$. Unstrained Ca$_{3}$BiBr$_{3}$ has a direct PBE band gap of 1.630 eV at $Γ$. Compression lowers the gap to 1.34 eV at -4 %, while tension raises it to 1.82 eV at +4 %. The dielectric function and absorption coefficient show strong visible absorption, 1.3 $\times$ 10$^{5}$ to 2.6 $\times$ 10$^{5}$ cm$^{-1}$ between 400 and 550 nm at every strain, in line with the Bi-6p and Ca-3d character of the band edges. The unstrained lattice is dynamically stable, every strained cell meets the Born criteria, and 4 % compression makes the crystal ductile. Al/FTO/CdS/Ca$_{3}$BiBr$_{3}$/Au cells, with CdS as the electron transport layer, were then simulated in SCAPS-1D for different absorber thicknesses, doping levels and defect densities. The best of the five strained cells, at -4 % strain with a 0.8 $μ$m absorber at 300 K, reached a fill factor (FF) of 87.53 %, a short-circuit current density ($J_{SC}$) of 32.61 mA cm$^{-2}$, an open-circuit voltage ($V_{OC}$) of 0.959 V and a power conversion efficiency (PCE) of 27.37 %, compared with 20.32 % for the unstrained cell. These results make compressed Ca$_{3}$BiBr$_{3}$ worth further study as a lead-free absorber for photovoltaic and optoelectronic devices.

## Summary (pipeline, original wording)

- **Problem:** Lead-free inorganic halide perovskites are attracting growing interest as solar absorbers.
- **Method:** Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cubic lead-free halide perovskite Ca$_{3}$BiBr$_{3}$.
- **Key result:** Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cubic lead-free halide perovskite Ca$_{3}$BiBr$_{3}$.
- **Claimed novelty:** Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cubic lead-free halide perovskite Ca$_{3}$BiBr$_{3}$.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $_{3}$; $_{3}$; $_{3}$
- **Source:** https://arxiv.org/abs/2612.33718v1
- **Key numbers:**
  - 4 reported value (%) — Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cu (source: https://arxiv.org/abs/2612.33718v1)
  - 4 reported value (%) — Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cu (source: https://arxiv.org/abs/2612.33718v1)
  - 1.63 reported value — Unstrained Ca$_{3}$BiBr$_{3}$ has a direct PBE band gap of 1.630 eV at $Γ$. (source: https://arxiv.org/abs/2612.33718v1)
  - 1.34 reported value — Compression lowers the gap to 1.34 eV at -4 %, while tension raises it to 1.82 eV at +4 %. (source: https://arxiv.org/abs/2612.33718v1)
  - 4 reported value (%) — Compression lowers the gap to 1.34 eV at -4 %, while tension raises it to 1.82 eV at +4 %. (source: https://arxiv.org/abs/2612.33718v1)
  - 1.82 reported value — Compression lowers the gap to 1.34 eV at -4 %, while tension raises it to 1.82 eV at +4 %. (source: https://arxiv.org/abs/2612.33718v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, first-principles density functional theory was used to examine how compressive and tensile strain from -4 % to +4 % alters the structural, electronic, optical and mechanical properties of the cubic lead-free halide; Al/FTO/CdS/Ca$_{3}$BiBr$_{3}$/Au cells, with CdS as the electron transport layer, were then simulated in SCAPS-1D for different absorber thicknesses, doping levels and defect densities.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-33718/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-33718/index.md#reproduction-report)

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
