# Calibrated uncertainty for the discovery of superionic solid electrolytes: a regime-routed cascade on a multimodal pretrained model

- Paper: [2612.44665](https://arxiv.org/abs/2612.44665v1)
- Authors: Igor Gabriel Ito Iwakiri, Rafael Bessa Loureiro, Nuno M. Delgado, Erick Giovani Sperandio Nascimento, Idelfonso B. R. Nogueira
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #46 · Score: 0.3051
- Topics: Batteries

## Abstract

A machine-learning surrogate trusted with discovery decisions must generalise from composition and available structure, and report uncertainty that a decision can use. Here we couple a multimodal pretrained model to a regime-routed cascade that outputs calibrated ionic-conductivity (sigma) estimates, and ask how much model a search needs by setting the cascade beside simpler models at each step. Trained on 1,103 measurements of lithium electrolytes, the cascade and a single-stage baseline with the same losses reach the same point accuracy (R^2 0.61 vs. 0.62), and both rank unseen compositions of known families: at room temperature, the 10% ranked first hold five times the base rate of fast conductors (sigma >= 1e-3 S/cm). The mean of the five nearest known compositions ranks about as well. The cascade's advantage is in its intervals. On the rows that each model ranks first, its native 90% intervals are 2.5 decades wide, against 3.5 for the baseline's and 3.4 for a quantile forest's, at a coverage of at least 96% with every interval centred in the same way. A discovery loop built on these intervals recovers fast conductors at 2.1x the random-screening rate (95% CI 2.0-2.1x), and at 1.3x (1.1-1.5x) for chemical families absent from the starting labels. A single-stage surrogate drives the loop about as fast, so what the cascade adds is the interval that each candidate carries. The pretrained model can read a crystal structure where one is available: its MACE, ORB and descriptor inputs raise a single-stage model's R^2 from 0.48 to 0.55 on the 215 rows that have them (95% CI of the gain -0.02 to 0.19), and on unseen compositions no gain is measured yet. Within known families, simple models already choose well which candidate to test first. The cascade adds a narrower range on those candidates, and the pretrained model a way to use structures, whose value can grow as databases gain them.

## Summary (pipeline, original wording)

- **Problem:** A machine-learning surrogate trusted with discovery decisions must generalise from composition and available structure, and report uncertainty that a decision can use.
- **Method:** Here we couple a multimodal pretrained model to a regime-routed cascade that outputs calibrated ionic-conductivity (sigma) estimates, and ask how much model a search needs by setting the cascade beside simpler models at each step.
- **Key result:** Trained on 1,103 measurements of lithium electrolytes, the cascade and a single-stage baseline with the same losses reach the same point accuracy (R^2 0.61 vs.
- **Claimed novelty:** 0.62), and both rank unseen compositions of known families: at room temperature, the 10% ranked first hold five times the base rate of fast conductors (sigma >= 1e-3 S/cm).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Here we couple a multimodal pretrained model to a regime-routed cascade that outputs calibrated ionic-conductivity (sigma) estimates, and ask how much model a search needs by setting the cascade beside simpler models at each step.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44665v1
- **Key numbers:**
  - 103 reported value — Trained on 1,103 measurements of lithium electrolytes, the cascade and a single-stage baseline with the same losses reach the same point accuracy (R^2 0.61 vs. (source: https://arxiv.org/abs/2612.44665v1)
  - 0.61 reported value — Trained on 1,103 measurements of lithium electrolytes, the cascade and a single-stage baseline with the same losses reach the same point accuracy (R^2 0.61 vs. (source: https://arxiv.org/abs/2612.44665v1)
  - 0.62 reported value — 0.62), and both rank unseen compositions of known families: at room temperature, the 10% ranked first hold five times the base rate of fast conductors (sigma >= 1e-3 S/cm). (source: https://arxiv.org/abs/2612.44665v1)
  - 10 reported value (%) — 0.62), and both rank unseen compositions of known families: at room temperature, the 10% ranked first hold five times the base rate of fast conductors (sigma >= 1e-3 S/cm). (source: https://arxiv.org/abs/2612.44665v1)
  - 90 reported value (%) — On the rows that each model ranks first, its native 90% intervals are 2.5 decades wide, against 3.5 for the baseline's and 3.4 for a quantile forest's, at a coverage of at least 96% with every interva (source: https://arxiv.org/abs/2612.44665v1)
  - 2.5 reported value — On the rows that each model ranks first, its native 90% intervals are 2.5 decades wide, against 3.5 for the baseline's and 3.4 for a quantile forest's, at a coverage of at least 96% with every interva (source: https://arxiv.org/abs/2612.44665v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: fast, surrogate
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here we couple a multimodal pretrained model to a regime-routed cascade that outputs calibrated ionic-conductivity (sigma) estimates, and ask how much model a search needs by setting the cascade beside simpler models at ; 0.62), and both rank unseen compositions of known families: at room temperature, the 10% ranked first hold five times the base rate of fast conductors (sigma >= 1e-3 S/cm).; On the rows that each model ranks first, its native 90% intervals are 2.5 decades wide, against 3.5 for the baseline's and 3.4 for a quantile forest's, at a coverage of at least 96% with every interval centred in the sam; Within known families, simple models already choose well which candidate to test first.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md

## Implementation

- Status: **not_attempted** · Template: `crystal_featurization`
- Files: `README.md`, `benchmark.py`, `demo.ipynb`, `requirements.txt`, `src/method.py`, `tests/test_method.py`
- [Prototype & source code](/research-forge-materials-energy-site/prototypes/2612-44665/index.md)
- [REPRODUCTION_REPORT.md](/research-forge-materials-energy-site/prototypes/2612-44665/index.md#reproduction-report)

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
