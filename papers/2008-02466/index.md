# Structural and optical properties of single- and few-layer magnetic semiconductor CrPS4

- Paper: [2008.02466](https://arxiv.org/abs/2008.02466v1)
- Authors: Jinhwan Lee, Taeg Yeoung Ko, Jung Hwa Kim, Hunyoung Bark, Byunggil Kang, Soon-Gil Jung, Tuson Park, Zonghoon Lee, Sunmin Ryu, Changgu Lee
- Published: 2020-08-06 · Venue: ACS Nano 11, 2017, 10935
- Citations: 0 (0 influential)
- Rank: #6 · Score: 0.0559
- Topics: Thermal Materials

## Abstract

Atomically thin binary 2-dimensional (2D) semiconductors exhibit diverse physical properties depending on their composition, structure and thickness. By adding another element in those materials, which will lead to formation of ternary 2D materials, the property and structure would greatly change and significantly expanded applications could be explored. In this work, we report structural and optical properties of atomically thin chromium thiophosphate (CrPS4), a ternary antiferromagnetic semiconductor. Its structural details were revealed by X-ray and electron diffractions. Transmission electron microscopy showed that preferentially-cleaved edges are parallel to diagonal Cr atom rows, which readily identified their crystallographic orientations. Strong in-plane optical anisotropy induced birefringence that also enabled efficient determination of crystallographic orientation using polarized microscopy. The lattice vibrations were probed by Raman spectroscopy for the first time and exhibited significant dependence on thickness of crystals exfoliated down to single layer. Optical absorption determined by reflectance contrast was dominated by d-d type transitions localized at Cr3+ ions, which was also responsible for the major photoluminescence peak at 1.31 eV. The spectral features in the absorption and emission spectra exhibited noticeable thickness-dependence and hinted a high photochemical activity for single layer CrPS4. The current structural and optical investigation will provide a firm basis for future study and application of this novel magnetic semiconductor.

## Summary (pipeline, original wording)

- **Problem:** Atomically thin binary 2-dimensional (2D) semiconductors exhibit diverse physical properties depending on their composition, structure and thickness.
- **Method:** By adding another element in those materials, which will lead to formation of ternary 2D materials, the property and structure would greatly change and significantly expanded applications could be explored.
- **Key result:** Atomically thin binary 2-dimensional (2D) semiconductors exhibit diverse physical properties depending on their composition, structure and thickness.
- **Claimed novelty:** The lattice vibrations were probed by Raman spectroscopy for the first time and exhibited significant dependence on thickness of crystals exfoliated down to single layer.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2008.02466v1
- **Key numbers:**
  - 1.31 reported value — Optical absorption determined by reflectance contrast was dominated by d-d type transitions localized at Cr3+ ions, which was also responsible for the major photoluminescence peak at 1.31 eV. (source: https://arxiv.org/abs/2008.02466v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: efficient, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: By adding another element in those materials, which will lead to formation of ternary 2D materials, the property and structure would greatly change and significantly expanded applications could be explored.; In this work, we report structural and optical properties of atomically thin chromium thiophosphate (CrPS4), a ternary antiferromagnetic semiconductor.; Its structural details were revealed by X-ray and electron diffractions.; The lattice vibrations were probed by Raman spectroscopy for the first time and exhibited significant dependence on thickness of crystals exfoliated down to single layer.; Optical absorption determined by reflectance contrast was dominated by d-d type transitions localized at Cr3+ ions, which was also responsible for the major photoluminescence peak at 1.31 eV.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2008-02466/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2008-02466/index.md#reproduction-report)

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
