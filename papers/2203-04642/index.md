# Electrical Vehicle Fleet Routing Accounting for Dynamic Battery Degradation

- Paper: [2203.04642](https://arxiv.org/abs/2203.04642v1)
- Authors: Daniel Gebbran, Jeppe Rich, Tomislav Dragicevic
- Published: 2022-03-09 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.0746
- Topics: Batteries

## Abstract

The increasing uptake of electrical vehicles (EVs) has increased the awareness of battery degradation costs and how they can be minimized. However, from a planning perspective it is difficult to integrate battery degradation models into existing route planning models and to assess how policies that aim at reducing battery degradation affect route planning costs and degradation across the fleet. In this paper, a simple transportation vehicle routing problem (VRP) is formulated as a mixed-integer nonlinear problem (MINLP), with a modification that allows monitoring the maximum and minimum depth-of-discharge (DoD) of the entire fleet. This allows us to measure the battery health degradation during the online optimization process. The results show that accounting for the impact of different route characteristics on battery degradation can have an impact on the route planning of the entire fleet as well as the battery degradation for all vehicles. The latter is achieved by forcing vehicles to adapt to certain DoD boundaries in the long term.

## Summary (pipeline, original wording)

- **Problem:** However, from a planning perspective it is difficult to integrate battery degradation models into existing route planning models and to assess how policies that aim at reducing battery degradation affect route planning costs and degradation across the fleet.
- **Method:** In this paper, a simple transportation vehicle routing problem (VRP) is formulated as a mixed-integer nonlinear problem (MINLP), with a modification that allows monitoring the maximum and minimum depth-of-discharge (DoD) of the entire fleet.
- **Key result:** The increasing uptake of electrical vehicles (EVs) has increased the awareness of battery degradation costs and how they can be minimized.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, from a planning perspective it is difficult to integrate battery degradation models into existing route planning models and to assess how policies that aim at reducing battery degradation affect route planning costs and degradation across the fleet.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2203.04642v1

## Buildability

- Method family: battery_degradation
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (battery_degradation); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (battery_degradation); +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The latter is achieved by forcing vehicles to adapt to certain DoD boundaries in the long term.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template battery_degradation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `battery_degradation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2203-04642/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2203-04642/index.md#reproduction-report)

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
