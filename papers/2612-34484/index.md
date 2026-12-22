# MAGMATOMIX/UMD: a parallel package for the analysis of molecular-dynamics simulations of melts and fluids

- Paper: [2612.34484](https://arxiv.org/abs/2612.34484v1)
- Authors: Razvan Caracas, Kevin Jiguet-Covex, Mathilde Andronaco, Ana Anzulovic, Tim F. G. Bögels, Anne H. Davis, Ozge Ozgurel, Adrien Saurety, Emma Stoutenburg, Xi Zhu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2977
- Topics: Superconductors

## Abstract

Molecular-dynamics simulations of melts and fluids contain a wealth of information, but its reliable extraction requires dedicated tools. Here, we present version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing of ab initio and classical molecular-dynamics simulations, which updates the package presented in 2021. It is built around a simple text format, the UMD file, which stores the trajectory and the thermodynamic conditions of a run, independently of the code that produced it. We now read the outputs of VASP (including on-the-fly machine-learning runs), ABINIT, CASTEP, CP2K, and LAMMPS. We add analyses of molecular orientations, rotational dynamics and entropy, compositional fluctuations, and the exchange of atoms between a melt and its gas (at the gas pressure) or between two condensed phases, such as liquid iron and a silicate melt. Every analysis works in cells of any shape and in NPT runs. All the statistical results come with errors that we calibrate on synthetic data: averages, heat capacities, diffusion coefficients and the diffusion tensor, viscosities, vibrational densities of states, harmonic and two-phase thermodynamics, and free energies from thermodynamic integration. An automated workflow runs the whole analysis and checks the quality of each run. A validation suite runs the scripts on reference simulations and on synthetic trajectories with exact answers. We process the snapshots in parallel, in batches sized from their bytes, which makes the whole analysis of a typical ab initio run six times faster than in version 2.12. Finally, we outline the path toward systems of up to a billion atoms.

## Summary (pipeline, original wording)

- **Problem:** Molecular-dynamics simulations of melts and fluids contain a wealth of information, but its reliable extraction requires dedicated tools.
- **Method:** Here, we present version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing of ab initio and classical molecular-dynamics simulations, which updates the package presented in 2021.
- **Key result:** Here, we present version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing of ab initio and classical molecular-dynamics simulations, which updates the package presented in 2021.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34484v1
- **Key numbers:**
  - 2021 reported value — Here, we present version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing of ab initio and classical molecular-dynamics simulations, which updates the package presented in 20 (source: https://arxiv.org/abs/2612.34484v1)
  - 2.12 reported value — We process the snapshots in parallel, in batches sized from their bytes, which makes the whole analysis of a typical ab initio run six times faster than in version 2.12. (source: https://arxiv.org/abs/2612.34484v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: efficient, fast, open-source
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here, we present version 3 of MAGMATOMIX/UMD, an open-source Python package for the post-processing of ab initio and classical molecular-dynamics simulations, which updates the package presented in 2021.; We now read the outputs of VASP (including on-the-fly machine-learning runs), ABINIT, CASTEP, CP2K, and LAMMPS.; We add analyses of molecular orientations, rotational dynamics and entropy, compositional fluctuations, and the exchange of atoms between a melt and its gas (at the gas pressure) or between two condensed phases, such as ; All the statistical results come with errors that we calibrate on synthetic data: averages, heat capacities, diffusion coefficients and the diffusion tensor, viscosities, vibrational densities of states, harmonic and two; We process the snapshots in parallel, in batches sized from their bytes, which makes the whole analysis of a typical ab initio run six times faster than in version 2.12.; Finally, we outline the path toward systems of up to a billion atoms.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
