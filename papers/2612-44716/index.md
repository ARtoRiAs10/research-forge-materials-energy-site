# Foundation-model knowledge distillation for high-throughput molecular dynamics across materials and interfaces

- Paper: [2612.44716](https://arxiv.org/abs/2612.44716v1)
- Authors: Feiyu Zhou, Wei Qiu, Zihan Yan, Zhiqiang Zhao, Wenwu Jiang, Denan Li, Yu Bao, Xinyu Zhang, Jiaduo Guo, Yi Hu, Hekai Bu, Bowen Zhang, Fengzijun Pan, Zhoulin Liu, Fengnian Zhuang, Shilin Deng, Pingyang Zhang, Xujiang Wang, Ziliang Wang, Zhongke Qu, Ke Zhou, Zepeng Fan, Yuanpeng Liu, Wenshan Yu, Yan Chen, Fei Shuang, Jiahui Liu, Shi Liu, Yizhou Zhu, Wengen Ouyang, Shigenobu Ogata, Yong Ni, Zheyong Fan, Yilun Liu, Shengying Yue, Penghua Ying
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.3089
- Topics: ML Interatomic Potentials, Composites, Thermal Materials

## Abstract

High-throughput materials discovery has largely focused on static properties, as screening dynamical properties requires accurate interatomic potentials and extensive molecular dynamics simulations. Here we present foundation-model knowledge distillation (FMKD), which trains compact, task-specific potentials on predictions from pretrained atomistic foundation models without additional density functional theory calculations. The distilled potentials achieve peak molecular dynamics throughputs two to five orders of magnitude higher than those of the benchmarked foundation models while capturing plastic deformation, thermal transport, ionic diffusion and chemical reactions. Comparisons across teachers reveal that even high-fidelity distillation can preserve systematic biases in water diffusivity and phase transition temperatures. Using FMKD, we screen 45 metal-diamond interfaces through nonequilibrium simulations and identify a thermal conductance scaling relation combining bulk vibrational properties with interfacial shear stiffness. Thus, FMKD extends high-throughput materials discovery to properties governed by collective atomic dynamics at finite temperatures and under nonequilibrium conditions.

## Summary (pipeline, original wording)

- **Problem:** High-throughput materials discovery has largely focused on static properties, as screening dynamical properties requires accurate interatomic potentials and extensive molecular dynamics simulations.
- **Method:** Here we present foundation-model knowledge distillation (FMKD), which trains compact, task-specific potentials on predictions from pretrained atomistic foundation models without additional density functional theory calculations.
- **Key result:** The distilled potentials achieve peak molecular dynamics throughputs two to five orders of magnitude higher than those of the benchmarked foundation models while capturing plastic deformation, thermal transport, ionic diffusion and chemical reactions.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44716v1
- **Key numbers:**
  - 45 reported value — Using FMKD, we screen 45 metal-diamond interfaces through nonequilibrium simulations and identify a thermal conductance scaling relation combining bulk vibrational properties with interfacial shear st (source: https://arxiv.org/abs/2612.44716v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we present foundation-model knowledge distillation (FMKD), which trains compact, task-specific potentials on predictions from pretrained atomistic foundation models without additional density functional theory calcu; Using FMKD, we screen 45 metal-diamond interfaces through nonequilibrium simulations and identify a thermal conductance scaling relation combining bulk vibrational properties with interfacial shear stiffness.; Thus, FMKD extends high-throughput materials discovery to properties governed by collective atomic dynamics at finite temperatures and under nonequilibrium conditions.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `property_predictor`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-44716/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-44716/index.md#reproduction-report)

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
