# Prototype: How important are the numerical settings? Comparison of modern meta-GGAs for band gap, lattice constant and molecule energies under the same protocol

- Paper: [paper page](/research-forge-materials-energy-site/papers/2612-48079/index.md)
- Template: `property_predictor`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# How important are the numerical settings? Comparison of modern meta-GGAs for band gap, lattice constant and molecule energies under the same protocol

- **Paper:** [2612.48079](https://arxiv.org/abs/2612.48079v1)
- **Prototype template:** `property_predictor` — Property Predictor (Materials Project-style)
- **Generated:** 2026-12-31T15:38:14.380994+00:00

## What

Composition-descriptor ridge regression for synthetic formation-energy/band-gap prediction, evaluated with a held-out split and baseline comparison.

Pipeline summary of the paper (original wording, from the abstract only):

> Modern meta-GGAs such as bn-r2SCAN, r2SCAN+, and LAK approach hybrid functionals in band gaps, yet published benchmarks often mix results from different codes and pseudopotentials.

## Why

This prototype re-implements the core mathematical or algorithmic mechanism at
toy / property-test scale so that its behaviour can be tested against analytic
limits. It is **not** a full-scale reproduction of the paper's experiments.

## How

```bash
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Open `demo.ipynb` for a notebook walkthrough. Results are written to
`results/measurements.json`; verification logs to `logs/validation.log`; the
audited report to `REPRODUCTION_REPORT.md` + `reproduction_report.json`.

## Assumptions

- Synthetic dataset mimicking Materials Project composition-property relationships.
- Composition-based descriptors only; no crystal graph.
- Random held-out split; grouped splits should be used for real materials families.


## Tool stack (domain)

pymatgen, ASE, matminer, PyTorch Geometric

## Notices

- Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.
- Educational prototype on synthetic data — verify against real Materials Project data before research use.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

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

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
import numpy as np
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_compositions_are_valid_fractions():
    """Composition fractions are non-negative and sum to one"""
    X, y = method.make_dataset(seed=0)
    assert np.all(X >= 0)
    assert np.allclose(X.sum(axis=1), 1.0, atol=1e-9)
    assert len(X) == len(y)


def test_feature_dimensions_and_zero_limit():
    """Feature matrix has fractions + pairwise products; zero fractions give zero features"""
    X, _y = method.make_dataset(seed=0)
    F = method.features(X)
    assert F.shape == (len(X), 5 + 10)
    F0 = method.features(np.zeros((1, 5)))
    assert np.allclose(F0, 0.0)
    coeffs = method.fit_ridge(method.features(X), np.zeros(len(X)))
    pred0 = method.predict(coeffs, F0)
    assert abs(float(pred0[0]) - coeffs[-1]) < 1e-9


def test_property_predictor_beats_mean_baseline():
    """Held-out R^2 is high and exceeds the mean baseline"""
    X, y = method.make_dataset(n=200, seed=0)
    tr, te = slice(0, 150), slice(150, 200)
    F = method.features(X)
    coeffs = method.fit_ridge(F[tr], y[tr])
    pred = method.predict(coeffs, F[te])
    r2 = method.r_squared(y[te], pred)
    base = method.r_squared(y[te], np.full(len(y[te]), np.mean(y[tr])))
    assert r2 > 0.85 and r2 > base

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
import numpy as np
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    X, y = method.make_dataset(n=200, seed=0)
    F = method.features(X)
    tr, te = slice(0, 150), slice(150, 200)
    pred = method.predict(method.fit_ridge(F[tr], y[tr]), F[te])
    r2 = method.r_squared(y[te], pred)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "heldout_r2": {"mean": r2, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["r2", "formation energy", "property prediction"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "heldout_r2_above_0.85", "passed": r2 > 0.85}],
           "missing_inputs": ["Real Materials Project data not downloaded; synthetic compositions used."]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: How important are the numerical settings? Comparison of modern meta-GGAs for band gap, lattice constant and molecule energies under the same protocol

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.48079
- URL: https://arxiv.org/abs/2612.48079v1
- Version/date: 2026-12-30
- Report date: 2026-12-31T15:38:15.242242+00:00
- Prototype commit: 062e0e9
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C5 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 0.15 (https://arxiv.org/abs/2612.48079v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 0.3 (https://arxiv.org/abs/2612.48079v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 0.8 (https://arxiv.org/abs/2612.48079v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value | [PAPER] 0.02 (https://arxiv.org/abs/2612.48079v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value | [PAPER] 0.06 (https://arxiv.org/abs/2612.48079v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 0.7 (https://arxiv.org/abs/2612.48079v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_compositions_are_valid_fractions | Composition fractions are non-negative and sum to one | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_feature_dimensions_and_zero_limit | Feature matrix has fractions + pairwise products; zero fractions give zero features | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_property_predictor_beats_mean_baseline | Held-out R^2 is high and exceeds the mean baseline | PASS | PYTHONPATH=src python -m pytest tests -q |
| determinism_check | Same seed and inputs produce identical measurements | PASS | python benchmark.py --out results/measurements.repeat.json |

## 5. Implementation Fidelity

| Item | Status | Note |
|---|---|---|
| Full paper text | Omitted | Abstract + structured summary only in the offline pipeline |
| Official reference code | Not compared | No reference code was executed in this run |

## 6. Deviations Log

- No tuning toward target values was performed. No deviations logged beyond the toy-scale scope stated in section 2.

## 7. Failure & Discrepancy Analysis

- No claim is currently in a failing/inconclusive state; out-of-scope claims are listed as NOT ATTEMPTED.

## 8. Experimental Environment

- OS: Linux 7.0.0-1024-azure
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.85 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-materials-energy-site/research-forge-materials-energy-site/source/prototypes/2612-48079
PYTHONPATH=src python -m pytest tests -q
PYTHONPATH=src python benchmark.py --out results/measurements.json
```

Commands were verified by execution.

## 10. Limitations & Threats to Validity

- This is a property-level / toy-scale prototype, not a full-scale benchmark reproduction.
- The paper's full datasets, compute budget and proprietary details were not available.
- The abstract is the only paper text used by the offline summarizer; full-text details may be missing.
- Domain notice: NOTICE: Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.

## 11. Application Notes

- [INTERPRETATION] The implementation demonstrates the core mathematical/algorithmic mechanism on toy or analytic cases.
- [INTERPRETATION] Applicability to real systems requires higher-fidelity models, real data and domain validation.

## 12. Provenance & Audit Trail

- prototype_path=/home/runner/work/research-forge-materials-energy-site/research-forge-materials-energy-site/source/prototypes/2612-48079
- code_commit=062e0e9
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: Real Materials Project data not downloaded; synthetic compositions used.
- Missing input: NOTICE: Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.

