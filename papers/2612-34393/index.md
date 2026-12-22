# Deep learning Kohn--Sham potentials for spectrally stable electronic structure and response

- Paper: [2612.34393](https://arxiv.org/abs/2612.34393v1)
- Authors: Tao Xia, Qiangqiang Gu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #21 · Score: 0.3175
- Topics: Composites, Thermal Materials

## Abstract

Machine learning of electronic Hamiltonians commonly relies on $E(3)$-equivariant neural networks to predict Kohn--Sham Hamiltonian matrix elements in localized atomic-orbital bases. However, in nonorthogonal bases, electronic spectra depend jointly on the Hamiltonian matrix $H$ and the overlap matrix $S$. Even sub-meV errors in the predicted elements of $H$ can be dramatically amplified by an ill-conditioned $S$, leading to substantial spectral distortions and spurious in-gap states. Paradoxically, enlarging the orbital basis to improve first-principles accuracy can further exacerbate the ill-conditioning of $S$. Here we introduce DeePTB-V, an equivariant framework that learns the Kohn--Sham potential through atom-centered multipole expansions and charge-conserving long-range electrostatics. We show that this formulation eliminates error amplification due to an ill-conditioned overlap matrix, providing a principled route to spectrally stable electronic structure learning. Trained exclusively on small-cell plane-wave calculations, DeePTB-V transfers across electronic basis sets without retraining, reproduces relativistic topological surface states in $\mathrm{Bi_2Se_3}$, and resolves sub-meV moiré flat bands in 2,382-atom twisted bilayer $\mathrm{MoS_2}$. Furthermore, analytic differentiation of the statically learned potential yields accurate electron--phonon couplings and Eliashberg spectra without derivative training labels.

## Summary (pipeline, original wording)

- **Problem:** However, in nonorthogonal bases, electronic spectra depend jointly on the Hamiltonian matrix $H$ and the overlap matrix $S$.
- **Method:** Here we introduce DeePTB-V, an equivariant framework that learns the Kohn--Sham potential through atom-centered multipole expansions and charge-conserving long-range electrostatics.
- **Key result:** Machine learning of electronic Hamiltonians commonly relies on $E(3)$-equivariant neural networks to predict Kohn--Sham Hamiltonian matrix elements in localized atomic-orbital bases.
- **Claimed novelty:** Paradoxically, enlarging the orbital basis to improve first-principles accuracy can further exacerbate the ill-conditioning of $S$.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, in nonorthogonal bases, electronic spectra depend jointly on the Hamiltonian matrix $H$ and the overlap matrix $S$.
- **Datasets:** MATH
- **Equations (LaTeX):** $E(3)$; $and the overlap matrix$; $. Even sub-meV errors in the predicted elements of$
- **Source:** https://arxiv.org/abs/2612.34393v1
- **Key numbers:**
  - 382 reported value — Trained exclusively on small-cell plane-wave calculations, DeePTB-V transfers across electronic basis sets without retraining, reproduces relativistic topological surface states in $\mathrm{Bi_2Se_3}$ (source: https://arxiv.org/abs/2612.34393v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (property_predictor)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Even sub-meV errors in the predicted elements of $H$ can be dramatically amplified by an ill-conditioned $S$, leading to substantial spectral distortions and spurious in-gap states.; Paradoxically, enlarging the orbital basis to improve first-principles accuracy can further exacerbate the ill-conditioning of $S$.; Here we introduce DeePTB-V, an equivariant framework that learns the Kohn--Sham potential through atom-centered multipole expansions and charge-conserving long-range electrostatics.; We show that this formulation eliminates error amplification due to an ill-conditioned overlap matrix, providing a principled route to spectrally stable electronic structure learning.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
