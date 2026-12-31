# Spin-orbital liquid state and liquid-gas metamagnetic transition on a pyrochlore lattice

- Paper: [2612.30567](https://arxiv.org/abs/2612.30567v1)
- Authors: Nan Tang, Yulia Gritsenko, Kenta Kimura, Subhro Bhattacharjee, Akito Sakai, Mingxuan Fu, Hikaru Takeda, Huiyuan Man, Kento Sugawara, Yosuke Matsumoto, Yasuyuki Shimura, Jiajia Wen, Collin Broholm, Hiroshi Sawa, Masashi Takigawa, Toshiro Sakakibara, Sergei Zherlitsyn, Joachim Wosnitza, Roderich Moessner, Satoru Nakatsuji
- Published: 2026-12-18 · Venue: Nature Physics 19, 92-98 (2023)
- Citations: 27 (0 influential)
- Rank: #6 · Score: 0.3913
- Topics: Batteries

## Abstract

Crystal structures with degenerate electronic orbitals are unstable towards lattice distortions that lift the degeneracy. While these Jahn-Teller distortions have profound effects on magnetism, they are typically unaffected by the onset of magnetic ordering because of a separation in energy scales. Here we show the contrary case in Pr$_2$Zr$_2$O$_7$, where orbital degeneracy remains down to the millikelvin range due to an interplay between spins and orbitals. Pr$_2$Zr$_2$O$_7$ is a multipolar spin ice with strongly localized 4$f$ electrons in an even number configuration, giving rise to a non-Kramers doublet that carries transverse quadrupolar and longitudinal dipolar moments. Our study of ultrapure single crystals of Pr$_2$Zr$_2$O$_7$ finds a comprehensive evidence for enhanced spin-orbital quantum dynamics of the non-Kramers doublet. This dynamical Jahn-Teller effect is encapsulated by the liquid-gas metamagnetic transition that is characteristic of spin ice being accompanied by strong lattice softening. This behaviour suggests that a spin-orbital liquid state forms on the pyrochlore lattice at low temperatures and low magnetic fields.

## Summary (pipeline, original wording)

- **Problem:** Crystal structures with degenerate electronic orbitals are unstable towards lattice distortions that lift the degeneracy.
- **Method:** Here we show the contrary case in Pr$_2$Zr$_2$O$_7$, where orbital degeneracy remains down to the millikelvin range due to an interplay between spins and orbitals.
- **Key result:** Here we show the contrary case in Pr$_2$Zr$_2$O$_7$, where orbital degeneracy remains down to the millikelvin range due to an interplay between spins and orbitals.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Here we show the contrary case in Pr$_2$Zr$_2$O$_7$, where orbital degeneracy remains down to the millikelvin range due to an interplay between spins and orbitals.
- **Datasets:** none
- **Equations (LaTeX):** $_2$; $_2$; $_7$
- **Source:** https://arxiv.org/abs/2612.30567v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: While these Jahn-Teller distortions have profound effects on magnetism, they are typically unaffected by the onset of magnetic ordering because of a separation in energy scales.; Here we show the contrary case in Pr$_2$Zr$_2$O$_7$, where orbital degeneracy remains down to the millikelvin range due to an interplay between spins and orbitals.; This dynamical Jahn-Teller effect is encapsulated by the liquid-gas metamagnetic transition that is characteristic of spin ice being accompanied by strong lattice softening.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-30567/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-30567/index.md#reproduction-report)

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
