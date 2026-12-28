# Elastic constants of multi-component EAM alloys from single-trajectory stress fluctuations

- Paper: [2612.40667](https://arxiv.org/abs/2612.40667v1)
- Authors: Rann Shikler, Menahem Krief, Yinon Ashkenazy
- Published: 2026-12-24 · Venue: Computer Physics Communications
- Citations: 0 (0 influential)
- Rank: #1 · Score: 0.4063
- Topics: ML Interatomic Potentials

## Abstract

Finite-temperature elastic constants connect an interatomic potential to the mechanical response of a crystalline alloy. They also probe the curvature of the potential-energy surface, where recent benchmarks find the largest errors of machine-learned potentials. The standard method strains the crystal several times and fits the stress or energy response. We instead obtain the full elasticity tensor from a single equilibrium trajectory of the unstrained crystal. An open-source molecular-dynamics code implements this estimator for embedded-atom-method (EAM) alloys in the NVT and NPT ensembles, using time-reversible, measure-preserving Nosé-Hoover-chain integrators. The recommended workflow fixes the zero-pressure volume in an NPT run and then computes the full tensor in NVT. For any number of components, the EAM pressure tensor, Born elastic constants, and configurational temperature are given in closed form. The implementation is verified against LAMMPS for binary Cu-Zn and ternary Ni-Al-Co alloys. The estimator is exact for a given potential and free of strained configurations and fitting. The computational cost scales approximately linearly with system size. On $α$-brass, the calculated elastic moduli reproduce the measured composition and temperature trends for 0-30 at.% Zn between 5 and 300 K, and agree with zero-temperature reference values for ordered Cu-Zn structures. Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experiment; the comparison is therefore limited by the potential, not by sampling. Paired kinetic and configurational temperatures provide a runtime consistency check on the forces.

## Summary (pipeline, original wording)

- **Problem:** Finite-temperature elastic constants connect an interatomic potential to the mechanical response of a crystalline alloy.
- **Method:** They also probe the curvature of the potential-energy surface, where recent benchmarks find the largest errors of machine-learned potentials.
- **Key result:** On $α$-brass, the calculated elastic moduli reproduce the measured composition and temperature trends for 0-30 at.% Zn between 5 and 300 K, and agree with zero-temperature reference values for ordered Cu-Zn structures.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\sim$
- **Source:** https://arxiv.org/abs/2612.40667v1
- **Key numbers:**
  - 30 reported value — On $α$-brass, the calculated elastic moduli reproduce the measured composition and temperature trends for 0-30 at.% Zn between 5 and 300 K, and agree with zero-temperature reference values for ordered (source: https://arxiv.org/abs/2612.40667v1)
  - 300 reported value (K) — On $α$-brass, the calculated elastic moduli reproduce the measured composition and temperature trends for 0-30 at.% Zn between 5 and 300 K, and agree with zero-temperature reference values for ordered (source: https://arxiv.org/abs/2612.40667v1)
  - 300 reported value (K) — Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experimen (source: https://arxiv.org/abs/2612.40667v1)
  - 2 reported value (%) — Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experimen (source: https://arxiv.org/abs/2612.40667v1)
  - 30 reported value — Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experimen (source: https://arxiv.org/abs/2612.40667v1)
  - 800 reported value (K) — Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experimen (source: https://arxiv.org/abs/2612.40667v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: benchmark, open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We instead obtain the full elasticity tensor from a single equilibrium trajectory of the unstrained crystal.; The recommended workflow fixes the zero-pressure volume in an NPT run and then computes the full tensor in NVT.; Replica studies place the statistical scatter of the NVT estimator at a few tenths of a percent at 300 K and at most about 2% at 30 at.% Zn and 800 K, well below the $\sim$10% deviation from experiment; the comparison is
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-40667/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-40667/index.md#reproduction-report)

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
