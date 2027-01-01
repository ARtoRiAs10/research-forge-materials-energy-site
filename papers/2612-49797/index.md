# Language models infer atomic structures from multimodal characterization data

- Paper: [2612.49797](https://arxiv.org/abs/2612.49797v1)
- Authors: Charles Rhys Campbell, Akshaya Ajith, Anuj Waje, Jaehyung Lee, Kamal Choudhary
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #2 · Score: 0.4172
- Topics: Batteries

## Abstract

Autonomous laboratories must determine the crystal structure of new materials from characterization data. We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision-language models, from 270 million to 14 billion parameters, to generate complete structures. Across 528 fine-tuning runs, we establish that knowing the space group raises the fraction of correctly predicted structures by a median of 17 percentage points, more than five times the gain from any measurement, among which X-ray diffraction and electron microscopy help most. Larger models reconstruct structures more accurately, and measurements given as images or as text perform alike. These results identify which measurements most constrain structure generation and set baselines for autonomous structure determination.

## Summary (pipeline, original wording)

- **Problem:** Autonomous laboratories must determine the crystal structure of new materials from characterization data.
- **Method:** We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision-language models, from 270 million to 14 billion parameters, to generate complete structures.
- **Key result:** We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision-language models, from 270 million to 14 billion parameters, to generate complete structures.
- **Claimed novelty:** Autonomous laboratories must determine the crystal structure of new materials from characterization data.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.49797v1
- **Key numbers:**
  - 14 reported value — We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision (source: https://arxiv.org/abs/2612.49797v1)
  - 270 reported value — We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision (source: https://arxiv.org/abs/2612.49797v1)
  - 14 reported value — We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision (source: https://arxiv.org/abs/2612.49797v1)
  - 528 reported value — Across 528 fine-tuning runs, we establish that knowing the space group raises the fraction of correctly predicted structures by a median of 17 percentage points, more than five times the gain from any (source: https://arxiv.org/abs/2612.49797v1)
  - 17 reported value (percent) — Across 528 fine-tuning runs, we establish that knowing the space group raises the fraction of correctly predicted structures by a median of 17 percentage points, more than five times the gain from any (source: https://arxiv.org/abs/2612.49797v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (crystal_featurization)
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: We introduce CharacterizationBench, which pairs crystal structures with eight types of simulated measurements spanning diffraction, microscopy and spectroscopy, and we fine-tune 14 language and vision-language models, fr; Across 528 fine-tuning runs, we establish that knowing the space group raises the fraction of correctly predicted structures by a median of 17 percentage points, more than five times the gain from any measurement, among 
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-49797/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-49797/index.md#reproduction-report)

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
