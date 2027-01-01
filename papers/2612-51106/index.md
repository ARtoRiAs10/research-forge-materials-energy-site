# PRAYOGA: an open, reproducible web platform from density functional theory and phonons to Berry-phase and transport properties

- Paper: [2612.51106](https://arxiv.org/abs/2612.51106v1)
- Authors: Sundeep Kapila, Bhaskaran Muralidharan
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3155
- Topics: Thermal Materials, Superconductors, ML Interatomic Potentials

## Abstract

PRAYOGA is an open-source web platform that takes a material from a density functional theory (DFT) calculation to its phonons and to Berry-phase and transport properties, a chain of codes whose separate inputs, conventions and failure modes make results hard to reproduce and to teach. It runs on a shared server or on the user's own hardware: Quantum ESPRESSO band structures, relaxations and phonons (by density functional perturbation theory or by finite displacements with phonopy), tight-binding models from Slater-Koster fits or Wannier90, and Berry curvature, Chern numbers, anomalous and spin Hall conductivities and Boltzmann transport on interchangeable engines (native, WannierBerri, postw90). Three plain recipe files record every input, so a result can be rerun and checked against stored values. Engines agree to 0.4% or better on the same model; the two phonon methods agree to within 2 cm^-1 once the supercell contains the path's points, and both match experiment for Si and MgO, as DFPT does for Ni and for most modes of Fe. The cross-checks show where method choices change an answer. Classes, assignments and illustrative projects support teaching.

## Summary (pipeline, original wording)

- **Problem:** PRAYOGA is an open-source web platform that takes a material from a density functional theory (DFT) calculation to its phonons and to Berry-phase and transport properties, a chain of codes whose separate inputs, conventions and failure modes make results hard to reproduce and to teach.
- **Method:** It runs on a shared server or on the user's own hardware: Quantum ESPRESSO band structures, relaxations and phonons (by density functional perturbation theory or by finite displacements with phonopy), tight-binding models from Slater-Koster fits or Wannier90, and Berry curvature, Chern numbers, anomalous and spin Hall conductivities and Boltzmann transport on interchangeable engines (native, WannierBerri, postw90).
- **Key result:** It runs on a shared server or on the user's own hardware: Quantum ESPRESSO band structures, relaxations and phonons (by density functional perturbation theory or by finite displacements with phonopy), tight-binding models from Slater-Koster fits or Wannier90, and Berry curvature, Chern numbers, anomalous and spin Hall conductivities and Boltzmann transport on interchangeable engines (native, WannierBerri, postw90).
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** PRAYOGA is an open-source web platform that takes a material from a density functional theory (DFT) calculation to its phonons and to Berry-phase and transport properties, a chain of codes whose separate inputs, conventions and failure modes make results hard to reproduce and to teach.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.51106v1
- **Key numbers:**
  - 0.4 reported value (%) — Engines agree to 0.4% or better on the same model; the two phonon methods agree to within 2 cm^-1 once the supercell contains the path's points, and both match experiment for Si and MgO, as DFPT does  (source: https://arxiv.org/abs/2612.51106v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: It runs on a shared server or on the user's own hardware: Quantum ESPRESSO band structures, relaxations and phonons (by density functional perturbation theory or by finite displacements with phonopy), tight-binding model
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
