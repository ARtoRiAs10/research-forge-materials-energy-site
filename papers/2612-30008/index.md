# Scalable Wannier Hamiltonian learning with long-range electrostatics for dynamically disordered materials

- Paper: [2612.30008](https://arxiv.org/abs/2612.30008v1)
- Authors: Haobo Wang, Fan Zheng
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #35 · Score: 0.3064
- Topics: ML Interatomic Potentials

## Abstract

Machine-learned electronic Hamiltonians enable large-scale electronic-structure simulations, but achieving both accuracy and scalability in dynamically disordered bulk materials remains challenging. Here, we develop a scalable computational framework using methylammonium lead iodide (MAPbI$_3$) as an example. By combining a Wannier Hamiltonian model with a machine-learned interatomic potential, this framework enables molecular dynamics simulations and Hamiltonian prediction for systems exceeding one million atoms. We design a graph neural network that integrates local atomic environments and long-range electrostatics, achieving accurate Hamiltonian predictions across supercells of different sizes and shapes. Our results demonstrate that long-range electrostatic interactions are critical for accurately predicting the electronic structure of dynamically disordered materials such as MAPbI$_3$ supercells. We further calculate electronic band gaps and optical absorption spectra at a finite temperature with spin-orbit coupling. It illustrates the potential of our approach to investigating structure-property relationships in dynamically disordered materials.

## Summary (pipeline, original wording)

- **Problem:** Machine-learned electronic Hamiltonians enable large-scale electronic-structure simulations, but achieving both accuracy and scalability in dynamically disordered bulk materials remains challenging.
- **Method:** Here, we develop a scalable computational framework using methylammonium lead iodide (MAPbI$_3$) as an example.
- **Key result:** Machine-learned electronic Hamiltonians enable large-scale electronic-structure simulations, but achieving both accuracy and scalability in dynamically disordered bulk materials remains challenging.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Machine-learned electronic Hamiltonians enable large-scale electronic-structure simulations, but achieving both accuracy and scalability in dynamically disordered bulk materials remains challenging.
- **Datasets:** none
- **Equations (LaTeX):** $_3$; $_3$
- **Source:** https://arxiv.org/abs/2612.30008v1

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: design, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we develop a scalable computational framework using methylammonium lead iodide (MAPbI$_3$) as an example.; By combining a Wannier Hamiltonian model with a machine-learned interatomic potential, this framework enables molecular dynamics simulations and Hamiltonian prediction for systems exceeding one million atoms.; We design a graph neural network that integrates local atomic environments and long-range electrostatics, achieving accurate Hamiltonian predictions across supercells of different sizes and shapes.; We further calculate electronic band gaps and optical absorption spectra at a finite temperature with spin-orbit coupling.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
