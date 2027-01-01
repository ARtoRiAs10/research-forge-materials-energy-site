# Accurate and efficient finite-temperature molecular dynamics across materials with a universal interatomic potential

- Paper: [2612.46237](https://arxiv.org/abs/2612.46237v1)
- Authors: Jing Wu, Yinan Wang, Xiaoyang Wang, Jiawei Huang, Shi Liu, Tiancheng Li, Han Wang
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3350
- Topics: ML Interatomic Potentials, Thermal Materials, Batteries, Solar/PV

## Abstract

Finite-temperature molecular dynamics requires accurate interatomic potentials and extensive sampling. Here we introduce DPA4-OpenMD, a universal machine-learning interatomic potential for such simulations. Its open training dataset, OpenMD, spans 83 elements and combines chemically diverse crystals from databases and structure searches with configurations selected from molecular dynamics trajectories of these crystals at 50--4000~K and 0--10~GPa. Although OpenMD contains only 3.1 million configurations labeled using density functional theory, 97\% fewer than in the OMat24 training set, DPA4-OpenMD generally matches or outperforms its OMat24-trained counterpart and other universal potentials in tests of defect energetics, solid--solid phase transitions, melting points and lattice thermal conductivity. In a single-GPU benchmark, it achieves 4.3--19.5 times the estimated saturated throughput of MACE-OMat, PET-MAD and MatterSim and accommodates at least twice as many atoms. We use DPA4-OpenMD to screen scandium nitride alloys for low lattice thermal conductivity, identifying tantalum as the most effective of five proposed dopants. The fine-tuned model predicts lithium self-diffusion coefficients directly from room-temperature simulations of solid electrolytes, revealing microscopic migration pathways. The accuracy and computational efficiency of DPA4-OpenMD make it practical to predict how material properties vary with composition, temperature and pressure across diverse materials, and to identify the atomic processes that drive those changes.

## Summary (pipeline, original wording)

- **Problem:** Finite-temperature molecular dynamics requires accurate interatomic potentials and extensive sampling.
- **Method:** Here we introduce DPA4-OpenMD, a universal machine-learning interatomic potential for such simulations.
- **Key result:** Here we introduce DPA4-OpenMD, a universal machine-learning interatomic potential for such simulations.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46237v1
- **Key numbers:**
  - 83 reported value — Its open training dataset, OpenMD, spans 83 elements and combines chemically diverse crystals from databases and structure searches with configurations selected from molecular dynamics trajectories of (source: https://arxiv.org/abs/2612.46237v1)
  - 50 reported value — Its open training dataset, OpenMD, spans 83 elements and combines chemically diverse crystals from databases and structure searches with configurations selected from molecular dynamics trajectories of (source: https://arxiv.org/abs/2612.46237v1)
  - 4000 reported value — Its open training dataset, OpenMD, spans 83 elements and combines chemically diverse crystals from databases and structure searches with configurations selected from molecular dynamics trajectories of (source: https://arxiv.org/abs/2612.46237v1)
  - 10 reported value — Its open training dataset, OpenMD, spans 83 elements and combines chemically diverse crystals from databases and structure searches with configurations selected from molecular dynamics trajectories of (source: https://arxiv.org/abs/2612.46237v1)
  - 3.1 reported value — Although OpenMD contains only 3.1 million configurations labeled using density functional theory, 97\% fewer than in the OMat24 training set, DPA4-OpenMD generally matches or outperforms its OMat24-tr (source: https://arxiv.org/abs/2612.46237v1)
  - 97 reported value — Although OpenMD contains only 3.1 million configurations labeled using density functional theory, 97\% fewer than in the OMat24 training set, DPA4-OpenMD generally matches or outperforms its OMat24-tr (source: https://arxiv.org/abs/2612.46237v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: efficient, benchmark, practical
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here we introduce DPA4-OpenMD, a universal machine-learning interatomic potential for such simulations.; We use DPA4-OpenMD to screen scandium nitride alloys for low lattice thermal conductivity, identifying tantalum as the most effective of five proposed dopants.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-46237/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-46237/index.md#reproduction-report)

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
