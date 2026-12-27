# Transport closures for charged porous materials

- Paper: [2612.41062](https://arxiv.org/abs/2612.41062v1)
- Authors: Ankur Gupta, Karthik R. Narasimhan
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #26 · Score: 0.3189
- Topics: Composites, Batteries

## Abstract

Charged porous materials are central to electrochemical energy storage, membrane separations, subsurface transport, and biological tissues, among other systems. In these media, three-dimensional pore geometry and connectivity span multiple length scales alongside nonlinear coupling among fluid, ionic, and electrostatic transport. As a result, connecting nano- and microstructure to macroscopic properties via explicit Onsager closures has remained elusive. Here, we address this challenge by combining large-scale GPU finite-element simulations with asymptotic and dimensional analysis. We perform over 850 three-dimensional continuum simulations spanning 48 periodic architectures (random packings, bicontinuous gyroids, and hierarchical networks) alongside blind tests on four real X-ray tomograms (rocks, beads, and a battery cathode). Across this entire library, transport organizes into five regimes governed by two dimensionless length ratios and the Dukhin number. We provide semi-analytical closure expressions that predict the full Onsager matrix across several orders of magnitude; while the two-lengthscale separation is validated computationally, the closures also reproduce sandstone and nanoporous-membrane trends from the literature. We demonstrate how these closures can be used for electrode inverse design, subsurface rock characterization, and plant xylem transport, opening new avenues for engineering charged porous media.

## Summary (pipeline, original wording)

- **Problem:** Here, we address this challenge by combining large-scale GPU finite-element simulations with asymptotic and dimensional analysis.
- **Method:** In these media, three-dimensional pore geometry and connectivity span multiple length scales alongside nonlinear coupling among fluid, ionic, and electrostatic transport.
- **Key result:** We perform over 850 three-dimensional continuum simulations spanning 48 periodic architectures (random packings, bicontinuous gyroids, and hierarchical networks) alongside blind tests on four real X-ray tomograms (rocks, beads, and a battery cathode).
- **Claimed novelty:** We demonstrate how these closures can be used for electrode inverse design, subsurface rock characterization, and plant xylem transport, opening new avenues for engineering charged porous media.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** As a result, connecting nano- and microstructure to macroscopic properties via explicit Onsager closures has remained elusive.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41062v1
- **Key numbers:**
  - 850 reported value — We perform over 850 three-dimensional continuum simulations spanning 48 periodic architectures (random packings, bicontinuous gyroids, and hierarchical networks) alongside blind tests on four real X-r (source: https://arxiv.org/abs/2612.41062v1)
  - 48 reported value — We perform over 850 three-dimensional continuum simulations spanning 48 periodic architectures (random packings, bicontinuous gyroids, and hierarchical networks) alongside blind tests on four real X-r (source: https://arxiv.org/abs/2612.41062v1)

## Buildability

- Method family: battery_degradation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (battery_degradation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (battery_degradation); +1: practical cues: design
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here, we address this challenge by combining large-scale GPU finite-element simulations with asymptotic and dimensional analysis.; We perform over 850 three-dimensional continuum simulations spanning 48 periodic architectures (random packings, bicontinuous gyroids, and hierarchical networks) alongside blind tests on four real X-ray tomograms (rocks,; Across this entire library, transport organizes into five regimes governed by two dimensionless length ratios and the Dukhin number.; We provide semi-analytical closure expressions that predict the full Onsager matrix across several orders of magnitude; while the two-lengthscale separation is validated computationally, the closures also reproduce sands; We demonstrate how these closures can be used for electrode inverse design, subsurface rock characterization, and plant xylem transport, opening new avenues for engineering charged porous media.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template battery_degradation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `battery_degradation`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-41062/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-41062/index.md#reproduction-report)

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
