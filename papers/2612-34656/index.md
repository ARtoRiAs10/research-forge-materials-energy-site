# MACE-MPC: A Transferable Machine-Learning Interatomic Potential for Monolayer-Protected Metal Nanoclusters

- Paper: [2612.34656](https://arxiv.org/abs/2612.34656v1)
- Authors: Vikas Tiwari, Rishu, Vishwas Tiwari, Tarak Karmakar
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.2998
- Topics: ML Interatomic Potentials

## Abstract

Monolayer-protected metal nanoclusters exhibit diverse structural and functional properties, yet their chemical complexity and limited reference data hinder the development of transferable machine-learning interatomic potentials. Here we introduce MACE-MPC, a transferable short-range machine-learning potential trained on a chemically diverse dataset of Au-, Ag- and Cu-based nanoclusters, heterometallic compositions, and diverse ligand chemistries. Reference configurations were generated with an active-learning workflow that combines machine-learning molecular dynamics with locality-sensitive-hashing selection of structurally distinct configurations. On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively. Geometry optimization of 676 experimental MPCs demonstrates transferability from predominantly ligand-truncated training configurations to fully ligated nanoclusters, with metal-core root-mean-square deviations below 0.5 A for most structures. Benchmarking against existing MACE foundation models demonstrates improved predictive accuracy, while comparisons with ab initio molecular dynamics simulations reveal good agreement in local metal-ligand coordination environments. Furthermore, temperature-dependent simulations and enhanced-sampling calculations of nanocluster dimerization illustrate the applicability of MACE-MPC beyond equilibrium structures. MACE-MPC provides a computationally efficient framework for investigating the structural dynamics of chemically diverse ligand-protected metal nanoclusters over extended timescales.

## Summary (pipeline, original wording)

- **Problem:** Monolayer-protected metal nanoclusters exhibit diverse structural and functional properties, yet their chemical complexity and limited reference data hinder the development of transferable machine-learning interatomic potentials.
- **Method:** Here we introduce MACE-MPC, a transferable short-range machine-learning potential trained on a chemically diverse dataset of Au-, Ag- and Cu-based nanoclusters, heterometallic compositions, and diverse ligand chemistries.
- **Key result:** On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34656v1
- **Key numbers:**
  - 98 reported value — On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively. (source: https://arxiv.org/abs/2612.34656v1)
  - 1.08 reported value — On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively. (source: https://arxiv.org/abs/2612.34656v1)
  - 2.0 reported value — On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively. (source: https://arxiv.org/abs/2612.34656v1)
  - 16.47 reported value — On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively. (source: https://arxiv.org/abs/2612.34656v1)
  - 26.8 reported value — On a held-out test set comprising 98 MPCs, MACE-MPC achieves composition-specific energy and force mean absolute errors of 1.08--2.00 meV/atom and 16.47--26.80 meV/A, respectively. (source: https://arxiv.org/abs/2612.34656v1)
  - 676 reported value — Geometry optimization of 676 experimental MPCs demonstrates transferability from predominantly ligand-truncated training configurations to fully ligated nanoclusters, with metal-core root-mean-square  (source: https://arxiv.org/abs/2612.34656v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: efficient, optimization, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce MACE-MPC, a transferable short-range machine-learning potential trained on a chemically diverse dataset of Au-, Ag- and Cu-based nanoclusters, heterometallic compositions, and diverse ligand chemistries
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
