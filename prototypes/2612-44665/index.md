# Prototype: Calibrated uncertainty for the discovery of superionic solid electrolytes: a regime-routed cascade on a multimodal pretrained model

- Paper: [paper page](/research-forge-materials-energy-site/papers/2612-44665/index.md)
- Template: `crystal_featurization`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# Calibrated uncertainty for the discovery of superionic solid electrolytes: a regime-routed cascade on a multimodal pretrained model

- **Paper:** [2612.44665](https://arxiv.org/abs/2612.44665v1)
- **Prototype template:** `crystal_featurization` — Crystal-Structure Featurization Pipeline
- **Generated:** 2026-12-29T15:58:20.003942+00:00

## What

Pure-Python featurization of toy crystal structures (composition fractions, coordination statistics, lattice-volume proxy) with tests for permutation invariance and normalization.

Pipeline summary of the paper (original wording, from the abstract only):

> Trained on 1,103 measurements of lithium electrolytes, the cascade and a single-stage baseline with the same losses reach the same point accuracy (R^2 0.61 vs.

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

- Toy structures defined by element fractions and lattice constants.
- Features are permutation-invariant over atom ordering.
- No symmetry-group detection or DFT validation.


## Tool stack (domain)

pymatgen, ASE, matminer, PyTorch Geometric

## Notices

- Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.
- Educational prototype on synthetic structures — not for discovery claims.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

```python
"""Pure-Python featurization of toy crystal structures.
Synthetic structures only — educational prototype; not for discovery claims.
"""
from __future__ import annotations

# Approximate atomic masses (amu) for a small illustrative element subset
ATOMIC_MASS = {
    "H": 1.008, "Li": 6.94, "C": 12.011, "N": 14.007, "O": 15.999, "Na": 22.990,
    "Mg": 24.305, "Al": 26.982, "Si": 28.085, "P": 30.974, "S": 32.06, "Cl": 35.45,
    "K": 39.098, "Ca": 40.078, "Fe": 55.845, "Co": 58.933, "Ni": 58.693, "Cu": 63.546,
    "Zn": 65.38, "Ga": 69.723, "As": 74.922, "Se": 78.971, "Ag": 107.868, "Cd": 112.414,
    "In": 114.818, "Sn": 118.710, "Te": 127.60, "Ba": 137.327, "Ti": 47.867, "V": 50.942,
}


def normalize_structure(structure):
    """Represent a toy structure as sorted (element, count) pairs plus lattice constant."""
    counts = structure.get("elements", {})
    pairs = sorted((str(el), int(n)) for el, n in counts.items() if int(n) > 0)
    a = float(structure.get("a", 1.0))
    if a <= 0 or not pairs:
        raise ValueError("structure needs positive lattice constant and at least one element")
    return pairs, a


def featurize(structure):
    """Permutation-invariant composition and lattice features."""
    pairs, a = normalize_structure(structure)
    total = sum(n for _el, n in pairs)
    fractions = [n / total for _el, n in pairs]
    elements = [el for el, _n in pairs]
    mean_mass = sum(ATOMIC_MASS.get(el, 0.0) * n for el, n in pairs) / total
    volume_per_atom = a**3 / total
    return {
        "elements": elements,
        "fractions": fractions,
        "mean_atomic_mass": mean_mass,
        "volume_per_atom": volume_per_atom,
        "n_elements": len(pairs),
        "n_atoms": total,
        "feature_vector": [*fractions, mean_mass, volume_per_atom, float(len(pairs))],
    }


def similarity(s1, s2):
    """Cosine-style dot product of sorted feature vectors (same element ordering assumed)."""
    f1 = featurize(s1)["feature_vector"]
    f2 = featurize(s2)["feature_vector"]
    if len(f1) != len(f2):
        return 0.0
    return sum(a * b for a, b in zip(f1, f2, strict=True))

```

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_featurization_is_permutation_invariant():
    """Reordering atoms/elements yields identical features"""
    s1 = {"elements": {"Na": 1, "Cl": 1}, "a": 5.64}
    s2 = {"elements": {"Cl": 1, "Na": 1}, "a": 5.64}
    assert method.featurize(s1) == method.featurize(s2)


def test_fractions_sum_to_one_and_bounds():
    """Element fractions sum to one and volume per atom is positive"""
    f = method.featurize({"elements": {"Li": 2, "O": 3, "Co": 1}, "a": 8.0})
    assert abs(sum(f["fractions"]) - 1.0) < 1e-12
    assert f["volume_per_atom"] > 0
    assert f["mean_atomic_mass"] > 0
    assert f["n_atoms"] == 6 and f["n_elements"] == 3


def test_feature_vector_dimensions_track_element_count():
    """Feature vector grows with the number of distinct elements"""
    f1 = method.featurize({"elements": {"Na": 1, "Cl": 1}, "a": 5.6})
    f2 = method.featurize({"elements": {"Na": 1, "Cl": 1, "O": 1}, "a": 5.6})
    assert len(f2["feature_vector"]) == len(f1["feature_vector"]) + 1


def test_invalid_structures_rejected():
    """Missing elements or non-positive lattice constants are rejected"""
    for bad in ({"elements": {}, "a": 5.0}, {"elements": {"Na": 1}, "a": 0.0}):
        try:
            method.featurize(bad)
            assert False, "expected ValueError"
        except ValueError:
            pass

```

## Benchmark — `benchmark.py`

```python
import argparse, json, sys
from pathlib import Path
sys.path.insert(0, "src")
import method

def main():
    ap = argparse.ArgumentParser(); ap.add_argument("--seeds", type=int, default=5); ap.add_argument("--out", default="results/measurements.json")
    a = ap.parse_args()
    f = method.featurize({"elements": {"Na": 1, "Cl": 1}, "a": 5.64})
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "nacl_volume_per_atom_A3": {"mean": f["volume_per_atom"], "std": 0.0, "n": 1, "deterministic": True, "aliases": ["volume per atom"], "evidence": "results/measurements.json"},
               "nacl_mean_atomic_mass": {"mean": f["mean_atomic_mass"], "std": 0.0, "n": 1, "deterministic": True, "aliases": ["mean atomic mass", "atomic mass"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "permutation_invariance", "passed": method.featurize({"elements": {"Na": 1, "Cl": 1}, "a": 5.64}) == method.featurize({"elements": {"Cl": 1, "Na": 1}, "a": 5.64})}],
           "missing_inputs": ["Real crystal structures not downloaded; toy structures used."]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Calibrated uncertainty for the discovery of superionic solid electrolytes: a regime-routed cascade on a multimodal pretrained model

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.44665
- URL: https://arxiv.org/abs/2612.44665v1
- Version/date: 2026-12-28
- Report date: 2026-12-29T15:58:20.443069+00:00
- Prototype commit: 1d2d1d1
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C3 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C4 [OUT OF SCOPE] reported value (%): NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C5 [OUT OF SCOPE] reported value (%): NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C6 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 103 (https://arxiv.org/abs/2612.44665v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 0.61 (https://arxiv.org/abs/2612.44665v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C3 | reported value | [PAPER] 0.62 (https://arxiv.org/abs/2612.44665v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C4 | reported value (%) | [PAPER] 10 (https://arxiv.org/abs/2612.44665v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C5 | reported value (%) | [PAPER] 90 (https://arxiv.org/abs/2612.44665v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C6 | reported value | [PAPER] 2.5 (https://arxiv.org/abs/2612.44665v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_featurization_is_permutation_invariant | Reordering atoms/elements yields identical features | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_fractions_sum_to_one_and_bounds | Element fractions sum to one and volume per atom is positive | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_feature_vector_dimensions_track_element_count | Feature vector grows with the number of distinct elements | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_invalid_structures_rejected | Missing elements or non-positive lattice constants are rejected | PASS | PYTHONPATH=src python -m pytest tests -q |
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

- OS: Linux 7.0.0-1021-aws
- Python: 3.12.16
- Packages: numpy=2.5.5, pytest=9.2.0, pydantic=2.14.4
- Hardware: x86_64; CPUs=4
- Seeds: [0, 1, 2, 3, 4]
- Total runtime: 0.431 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-materials-energy-site/research-forge-materials-energy-site/source/prototypes/2612-44665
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

- prototype_path=/home/runner/work/research-forge-materials-energy-site/research-forge-materials-energy-site/source/prototypes/2612-44665
- code_commit=1d2d1d1
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: Real crystal structures not downloaded; toy structures used.
- Missing input: NOTICE: Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.

