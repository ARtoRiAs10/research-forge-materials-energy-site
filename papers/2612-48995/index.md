# A generative language-model route from compositions to DFT-tested magnetic candidates in the Ce-Co-Fe-Cu system

- Paper: [2612.48995](https://arxiv.org/abs/2612.48995v1)
- Authors: Yong Wei, Hanning Chen, Tej Lamichhane, Lai Wei, Hongyu Yan, Xiuping Tao
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #4 · Score: 0.4076
- Topics: ML Interatomic Potentials

## Abstract

Cerium, the most abundant rare earth, is mined in surplus. We ask which compositions of cerium with cobalt, iron, and copper carry a net magnetic moment, and in which crystal structures. A generative language model proposes compositions, and CIF-LLaMA, a fine-tuned Llama 3, writes their structures from the cell composition alone. A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. Thirteen compositions absent from the training corpora, which CIF-LLaMA returned consistently, lie within 0.04 eV/atom of the convex hull and reach that moment. Five lie inside a solid solution that experiment has made, so they validate both models. The other eight, with no known phase, are proposed for synthesis. The potential and the screen make large generative searches feasible.

## Summary (pipeline, original wording)

- **Problem:** Cerium, the most abundant rare earth, is mined in surplus.
- **Method:** We ask which compositions of cerium with cobalt, iron, and copper carry a net magnetic moment, and in which crystal structures.
- **Key result:** A generative language model proposes compositions, and CIF-LLaMA, a fine-tuned Llama 3, writes their structures from the cell composition alone.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $_2$
- **Source:** https://arxiv.org/abs/2612.48995v1
- **Key numbers:**
  - 167 reported value — A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). (source: https://arxiv.org/abs/2612.48995v1)
  - 823 reported value — A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). (source: https://arxiv.org/abs/2612.48995v1)
  - 371 reported value — A universal potential and a magnetism screen reduce 167,823 valid structures to 371 for density functional theory (DFT). (source: https://arxiv.org/abs/2612.48995v1)
  - 0.011 reported value — DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. (source: https://arxiv.org/abs/2612.48995v1)
  - 90 reported value (%) — DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. (source: https://arxiv.org/abs/2612.48995v1)
  - 371 reported value — DFT reproduced the potential's energies to 0.011 eV/atom on average, and 90% of the 371 reach the DFT moment of ferromagnetic CeFe$_2$. (source: https://arxiv.org/abs/2612.48995v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (crystal_featurization)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We ask which compositions of cerium with cobalt, iron, and copper carry a net magnetic moment, and in which crystal structures.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-48995/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-48995/index.md#reproduction-report)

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
