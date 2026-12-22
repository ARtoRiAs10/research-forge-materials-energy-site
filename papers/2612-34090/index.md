# Machine-Learned Polymorph Energetics and Phase Selection in Hafnia

- Paper: [2612.34090](https://arxiv.org/abs/2612.34090v1)
- Authors: Sukriti Manna, Shola Folarin, Sraddha Agrawal, Abibat Adekoya-Olowofela, Panchapakesan Ganesh, Pierre Darancet, Subramanian K. R. S. Sankaranarayanan
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #41 · Score: 0.2950
- Topics: ML Interatomic Potentials, Superconductors, Thermal Materials, Solar/PV

## Abstract

Hafnium oxide (HfO2) is a leading silicon-compatible ferroelectric, but which polymorph forms in a device depends on energy differences of a few meV per atom that shift with strain, field, and temperature. Machine-learned interatomic potentials promise to resolve this competition at density-functional accuracy, yet whether that accuracy yields correct phase prediction has rarely been tested. We test it with an equivariant message-passing potential (MACE) trained on density-functional theory (DFT) data from the Perdew-Burke-Ernzerhof (PBE) functional. For structures outside its training set, the model reproduces DFT polymorph energies with a mean absolute error (MAE) of 0.8 meV/atom, phase-crossing pressures under compression and tension to within 0.1 GPa, elastic constants with an MAE of 2.3 GPa, phonon dispersions, and the energy maxima along six transformation paths, including the nearly barrierless tetragonal-to-polar path, to within 0.3 meV/atom. It also matches measured Raman frequencies and elastic moduli. A foundation model and two Gaussian approximation potentials miss the same benchmarks by one to two orders of magnitude. On heating, however, molecular dynamics and thermodynamic integration show monoclinic HfO2 transforming at 2200 K not to the observed tetragonal phase but to the orthorhombic, six-fold coordinated Pbcn phase. We attribute this to the PBE landscape, which the model reproduces: Pbcn lies below the tetragonal phase, and the PBE volume overestimate acts as a tension of a few GPa that favors open phases. Fidelity to a DFT reference is thus necessary but not sufficient for temperature-driven phase selection; in hafnia, the limitation appears to lie in the reference rather than in the fit.

## Summary (pipeline, original wording)

- **Problem:** On heating, however, molecular dynamics and thermodynamic integration show monoclinic HfO2 transforming at 2200 K not to the observed tetragonal phase but to the orthorhombic, six-fold coordinated Pbcn phase.
- **Method:** Machine-learned interatomic potentials promise to resolve this competition at density-functional accuracy, yet whether that accuracy yields correct phase prediction has rarely been tested.
- **Key result:** Hafnium oxide (HfO2) is a leading silicon-compatible ferroelectric, but which polymorph forms in a device depends on energy differences of a few meV per atom that shift with strain, field, and temperature.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** On heating, however, molecular dynamics and thermodynamic integration show monoclinic HfO2 transforming at 2200 K not to the observed tetragonal phase but to the orthorhombic, six-fold coordinated Pbcn phase.; Fidelity to a DFT reference is thus necessary but not sufficient for temperature-driven phase selection; in hafnia, the limitation appears to lie in the reference rather than in the fit.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34090v1
- **Key numbers:**
  - 0.8 reported value — For structures outside its training set, the model reproduces DFT polymorph energies with a mean absolute error (MAE) of 0.8 meV/atom, phase-crossing pressures under compression and tension to within  (source: https://arxiv.org/abs/2612.34090v1)
  - 0.1 reported value — For structures outside its training set, the model reproduces DFT polymorph energies with a mean absolute error (MAE) of 0.8 meV/atom, phase-crossing pressures under compression and tension to within  (source: https://arxiv.org/abs/2612.34090v1)
  - 2.3 reported value — For structures outside its training set, the model reproduces DFT polymorph energies with a mean absolute error (MAE) of 0.8 meV/atom, phase-crossing pressures under compression and tension to within  (source: https://arxiv.org/abs/2612.34090v1)
  - 0.3 reported value — For structures outside its training set, the model reproduces DFT polymorph energies with a mean absolute error (MAE) of 0.8 meV/atom, phase-crossing pressures under compression and tension to within  (source: https://arxiv.org/abs/2612.34090v1)
  - 2200 reported value (K) — On heating, however, molecular dynamics and thermodynamic integration show monoclinic HfO2 transforming at 2200 K not to the observed tetragonal phase but to the orthorhombic, six-fold coordinated Pbc (source: https://arxiv.org/abs/2612.34090v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We test it with an equivariant message-passing potential (MACE) trained on density-functional theory (DFT) data from the Perdew-Burke-Ernzerhof (PBE) functional.; A foundation model and two Gaussian approximation potentials miss the same benchmarks by one to two orders of magnitude.; We attribute this to the PBE landscape, which the model reproduces: Pbcn lies below the tetragonal phase, and the PBE volume overestimate acts as a tension of a few GPa that favors open phases.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
