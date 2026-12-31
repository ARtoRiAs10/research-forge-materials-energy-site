# A Scale-Normalized Riemannian Descriptor Metric for Potential Energy Surface Exploration

- Paper: [2612.33914](https://arxiv.org/abs/2612.33914v1)
- Authors: Rohit Goswami
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #10 · Score: 0.3739
- Topics: ML Interatomic Potentials, Superconductors

## Abstract

Relaxation, path optimization and saddle search on a potential energy surface take steps whose length a metric sets. Cartesian coordinates weight stiff stretches, soft torsions and rigid rotations alike, and bonded internal coordinates may fail when bonds break. Here, we present a Riemannian metric obtained by pulling symmetry-invariant descriptors back through their analytic Jacobians, regularized in closed form by Oracle Approximating Shrinkage. Any positive-definite metric preserves every stationary point, its Morse index and the barriers entering adaptive kinetic Monte Carlo. The basins of attraction, and with them the saddle a search reaches, depend on it. On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against 12/18 concerted saddles for Cartesian bands. With its hand-off measured in the same metric, off-path climbing-image NEB certifies 18/18. It also serves relaxation and multi-saddle search.

## Summary (pipeline, original wording)

- **Problem:** Relaxation, path optimization and saddle search on a potential energy surface take steps whose length a metric sets.
- **Method:** Here, we present a Riemannian metric obtained by pulling symmetry-invariant descriptors back through their analytic Jacobians, regularized in closed form by Oracle Approximating Shrinkage.
- **Key result:** On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against 12/18 concerted saddles for Cartesian bands.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Cartesian coordinates weight stiff stretches, soft torsions and rigid rotations alike, and bonded internal coordinates may fail when bonds break.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.33914v1
- **Key numbers:**
  - 52 reported value — On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against  (source: https://arxiv.org/abs/2612.33914v1)
  - 54 reported value — On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against  (source: https://arxiv.org/abs/2612.33914v1)
  - 0.56 reported value (x) — On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against  (source: https://arxiv.org/abs/2612.33914v1)
  - 0.71 reported value (x) — On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against  (source: https://arxiv.org/abs/2612.33914v1)
  - 12 reported value — On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against  (source: https://arxiv.org/abs/2612.33914v1)
  - 18 reported value — On two machine-learned interatomic potentials, Riemannian climbing-image nudged elastic bands reach 52/54 certified index-1 saddles with 0.56x (SOAP) to 0.71x (ACE) the Cartesian force calls, against  (source: https://arxiv.org/abs/2612.33914v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Relaxation, path optimization and saddle search on a potential energy surface take steps whose length a metric sets.; Here, we present a Riemannian metric obtained by pulling symmetry-invariant descriptors back through their analytic Jacobians, regularized in closed form by Oracle Approximating Shrinkage.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-33914/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-33914/index.md#reproduction-report)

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
