# From Octahedra to Tetrahedra: Navigating the Phase Space of ABI$_4$ Iodides Toward an Ultrathin CuBiI$_4$ Absorber

- Paper: [2612.37058](https://arxiv.org/abs/2612.37058v1)
- Authors: Christos Tyrpenou, Mikaël Kepenekian, George Volonakis
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3589
- Topics: Solar/PV

## Abstract

Cation disorder in ternary metal halides complicates the determination of their crystal structures and obscures the relationship between composition, coordination chemistry, and optoelectronic properties. Here, we explore the configurational phase space of lead-free AB$\mathrm{I}_4$ double iodide salts (A = Ag, Cu; B = Bi, Sb, In) through high-throughput first-principles calculations and diffraction-based classification of 80 crystal structure prototypes. Coordination preferences follow composition: Ag-based Bi and Sb compounds favor octahedral environments, their Cu-based counterparts adopt spinel-type configurations, and In-based compounds stabilize tetrahedral frameworks. Only the In-based compounds are predicted to be stable with respect to their binary precursors, the Bi and Sb compounds lying marginally above them, and none of the predicted lowest-energy polymorphs has been observed experimentally. The $ns^2$ lone pairs of Bi and Sb promote strong optical absorption, while theoretical indoor photovoltaic efficiencies are limited by band gaps near 2~eV, optical selection rules, and recombination losses. CuBi$\mathrm{I}_4$ is a notable exception: its efficiency saturates at an absorber thickness of about 200~nm and exceeds that of Cs$_2$AgBi$_2$I$_9$ below about 350~nm, making it a candidate thin-film indoor absorber.

## Summary (pipeline, original wording)

- **Problem:** Cation disorder in ternary metal halides complicates the determination of their crystal structures and obscures the relationship between composition, coordination chemistry, and optoelectronic properties.
- **Method:** Here, we explore the configurational phase space of lead-free AB$\mathrm{I}_4$ double iodide salts (A = Ag, Cu; B = Bi, Sb, In) through high-throughput first-principles calculations and diffraction-based classification of 80 crystal structure prototypes.
- **Key result:** Here, we explore the configurational phase space of lead-free AB$\mathrm{I}_4$ double iodide salts (A = Ag, Cu; B = Bi, Sb, In) through high-throughput first-principles calculations and diffraction-based classification of 80 crystal structure prototypes.
- **Claimed novelty:** Here, we explore the configurational phase space of lead-free AB$\mathrm{I}_4$ double iodide salts (A = Ag, Cu; B = Bi, Sb, In) through high-throughput first-principles calculations and diffraction-based classification of 80 crystal structure prototypes.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathrm{I}_4$; $ns^2$; $\mathrm{I}_4$
- **Source:** https://arxiv.org/abs/2612.37058v1
- **Key numbers:**
  - 80 reported value — Here, we explore the configurational phase space of lead-free AB$\mathrm{I}_4$ double iodide salts (A = Ag, Cu; B = Bi, Sb, In) through high-throughput first-principles calculations and diffraction-ba (source: https://arxiv.org/abs/2612.37058v1)
  - 200 reported value — CuBi$\mathrm{I}_4$ is a notable exception: its efficiency saturates at an absorber thickness of about 200~nm and exceeds that of Cs$_2$AgBi$_2$I$_9$ below about 350~nm, making it a candidate thin-film (source: https://arxiv.org/abs/2612.37058v1)
  - 350 reported value — CuBi$\mathrm{I}_4$ is a notable exception: its efficiency saturates at an absorber thickness of about 200~nm and exceeds that of Cs$_2$AgBi$_2$I$_9$ below about 350~nm, making it a candidate thin-film (source: https://arxiv.org/abs/2612.37058v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we explore the configurational phase space of lead-free AB$\mathrm{I}_4$ double iodide salts (A = Ag, Cu; B = Bi, Sb, In) through high-throughput first-principles calculations and diffraction-based classification o; The $ns^2$ lone pairs of Bi and Sb promote strong optical absorption, while theoretical indoor photovoltaic efficiencies are limited by band gaps near 2~eV, optical selection rules, and recombination losses.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-37058/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-37058/index.md#reproduction-report)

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
