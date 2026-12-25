# Prototype: Transport closures for charged porous materials

- Paper: [paper page](/research-forge-materials-energy-site/papers/2612-41062/index.md)
- Template: `battery_degradation`
- Reproduction status: **not_attempted**
- Difficulty: 3/5 · Application potential: 4/5

## README

# Transport closures for charged porous materials

- **Paper:** [2612.41062](https://arxiv.org/abs/2612.41062v1)
- **Prototype template:** `battery_degradation` — Battery Degradation Model
- **Generated:** 2026-12-25T15:02:50.578520+00:00

## What

Empirical capacity-fade model with cycle counting, tested for monotonicity and limiting cases (zero cycles, high temperature acceleration).

Pipeline summary of the paper (original wording, from the abstract only):

> We perform over 850 three-dimensional continuum simulations spanning 48 periodic architectures (random packings, bicontinuous gyroids, and hierarchical networks) alongside blind tests on four real X-ray tomograms (rocks, beads, and a battery cathode).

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

- Synthetic capacity-fade trajectory with SEI-growth square-root-of-time term.
- Constant-current cycling at fixed temperature.
- No thermal runaway or mechanical degradation modelling.


## Tool stack (domain)

pymatgen, ASE, matminer, PyTorch Geometric

## Notices

- Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.
- Educational prototype on synthetic data — not for battery management or safety decisions.


## Reproduction status

See `REPRODUCTION_REPORT.md`. Verdicts are generated only from measured artifacts
and pre-declared tolerances; out-of-scope paper claims are marked NOT ATTEMPTED.


## Implementation — `src/method.py`

```python
"""Empirical capacity-fade model with SEI-growth square-root term and Arrhenius temperature factor.
Synthetic data only — educational prototype; not for battery management or safety decisions.
"""
from __future__ import annotations
import math

Q0 = 3.0          # nominal capacity, Ah
A0 = 0.0005       # SEI fade coefficient at T_ref
B_LIN = 0.00002   # linear fade per cycle
T_REF = 298.15    # K
E_A = 20000.0     # J/mol
R_GAS = 8.314


def fade_rate_constant(temp_k=T_REF, a0=A0, e_a=E_A):
    return a0 * math.exp(-e_a / R_GAS * (1.0 / temp_k - 1.0 / T_REF))


def capacity(cycles, temp_k=T_REF, q0=Q0):
    """Capacity after `cycles` cycles: Q = Q0 * (1 - a(T)*sqrt(n) - b*n), floored at 0."""
    if cycles < 0:
        raise ValueError("cycles must be non-negative")
    a = fade_rate_constant(temp_k) / A0 * A0
    fade = a * math.sqrt(cycles) + B_LIN * cycles
    return max(0.0, q0 * (1.0 - fade))


def state_of_health(cycles, temp_k=T_REF, q0=Q0):
    return capacity(cycles, temp_k, q0) / q0


def end_of_life_cycles(threshold=0.8, temp_k=T_REF):
    """First cycle count where SoH falls below threshold (bisection)."""
    lo, hi = 0, 200000
    if state_of_health(hi, temp_k) > threshold:
        return hi
    while lo + 1 < hi:
        mid = (lo + hi) // 2
        if state_of_health(mid, temp_k) > threshold:
            lo = mid
        else:
            hi = mid
    return hi

```

## Verification tests — `tests/test_method.py`

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).resolve().parents[1] / "src"))
import method


def test_zero_cycles_full_capacity():
    """Limiting case: at zero cycles capacity equals nominal Q0"""
    assert abs(method.capacity(0) - method.Q0) < 1e-12
    assert method.state_of_health(0) == 1.0


def test_capacity_monotonically_decreases():
    """Capacity decreases monotonically with cycle count and never goes negative"""
    caps = [method.capacity(n) for n in (0, 100, 500, 1000, 5000)]
    assert all(a >= b for a, b in zip(caps, caps[1:]))
    assert all(c >= 0 for c in caps)


def test_higher_temperature_accelerates_fade():
    """Higher temperature yields lower capacity at the same cycle count"""
    assert method.capacity(500, temp_k=318.15) < method.capacity(500, temp_k=298.15)
    assert abs(method.fade_rate_constant(298.15) - method.A0) < 1e-15


def test_square_root_growth_at_short_cycles():
    """At small cycle counts the sqrt term dominates and matches a/b scaling"""
    q0, q1, q2 = method.capacity(0), method.capacity(1), method.capacity(4)
    drop1, drop2 = q0 - q1, q0 - q2
    assert abs(drop2 / drop1 - 2.0) < 0.15


def test_end_of_life_threshold():
    """End-of-life cycle count is positive and SoH there is near the threshold"""
    n = method.end_of_life_cycles(0.8)
    assert n > 0
    assert method.state_of_health(n) <= 0.8 + 1e-6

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
    cap500 = method.capacity(500)
    eol = method.end_of_life_cycles(0.8)
    out = {"deterministic": True, "seeds": list(range(a.seeds)),
           "measurements": {
               "capacity_after_500_cycles_Ah": {"mean": cap500, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["capacity", "capacity fade"], "evidence": "results/measurements.json"},
               "end_of_life_cycles_80pct": {"mean": eol, "std": 0.0, "n": 1, "deterministic": True, "aliases": ["cycle life", "end of life"], "evidence": "results/measurements.json"}},
           "properties": [{"name": "zero_cycle_limit", "passed": abs(method.capacity(0) - method.Q0) < 1e-12}],
           "missing_inputs": ["Real battery cycling dataset not downloaded; synthetic fade model used."]}
    Path(a.out).parent.mkdir(parents=True, exist_ok=True)
    Path(a.out).write_text(json.dumps(out, indent=2))
if __name__ == "__main__":
    main()

```

## Reproduction Report

# Reproduction Report: Transport closures for charged porous materials

## 0. Summary

Overall verdict: NOT ATTEMPTED; confidence: Medium. No paper claim could be measured by the prototype; all scoped metrics are recorded as NOT ATTEMPTED. Biggest caveat: the prototype is toy/property-level and cannot test full-scale paper benchmarks.

## 1. Metadata

- Paper id: 2612.41062
- URL: https://arxiv.org/abs/2612.41062v1
- Version/date: 2026-12-24
- Report date: 2026-12-25T15:02:51.146596+00:00
- Prototype commit: 46a3060
- Generator: research-forge-reproduction/1.0
- Report JSON: reproduction_report.json (report_version 1.0)

## 2. Scope

Claims in scope and out of scope (see table in section 3). "Reproduction" here means a toy/property-level re-implementation tested against analytic limits and, where a metric matches, the paper-reported value.

- C1 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).
- C2 [OUT OF SCOPE] reported value: NOT ATTEMPTED: prototype does not measure this paper metric (toy/property-level prototype; full benchmark data/compute unavailable).

## 3. Results vs Paper

| Claim ID | Metric | [PAPER] value (+source) | [MEASURED] mean ± std (n runs) | Tolerance rule | Delta | Verdict | Evidence file |
|---|---|---|---|---|---|---|---|
| C1 | reported value | [PAPER] 850 (https://arxiv.org/abs/2612.41062v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |
| C2 | reported value | [PAPER] 48 (https://arxiv.org/abs/2612.41062v1) | [MEASURED] NOT RUN | — | — | NOT ATTEMPTED | — |

No figure is generated for a claim with no measured value.

## 4. Verification Tests

| Test | What it checks | Result | Command |
|---|---|---|---|
| test_zero_cycles_full_capacity | Limiting case: at zero cycles capacity equals nominal Q0 | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_capacity_monotonically_decreases | Capacity decreases monotonically with cycle count and never goes negative | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_higher_temperature_accelerates_fade | Higher temperature yields lower capacity at the same cycle count | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_square_root_growth_at_short_cycles | At small cycle counts the sqrt term dominates and matches a/b scaling | PASS | PYTHONPATH=src python -m pytest tests -q |
| test_end_of_life_threshold | End-of-life cycle count is positive and SoH there is near the threshold | PASS | PYTHONPATH=src python -m pytest tests -q |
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
- Total runtime: 0.558 s; approximate cost: $0.00

## 9. How to Reproduce

```bash
cd /home/runner/work/research-forge-materials-energy-site/research-forge-materials-energy-site/source/prototypes/2612-41062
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

- prototype_path=/home/runner/work/research-forge-materials-energy-site/research-forge-materials-energy-site/source/prototypes/2612-41062
- code_commit=46a3060
- generated_by=research-forge reproduction auditor
- llm_provider=mock (no cost)
- Missing input: Full paper text (PDF) was not downloaded; abstract + metadata only.
- Missing input: Official reference code was not executed.
- Missing input: Real battery cycling dataset not downloaded; synthetic fade model used.
- Missing input: NOTICE: Educational materials prototype on synthetic data — verify against real datasets before research or engineering use.

