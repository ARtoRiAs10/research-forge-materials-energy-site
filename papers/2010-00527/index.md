# Regional Embedding Enables High-Level Quantum Chemistry for Surface Science

- Paper: [2010.00527](https://arxiv.org/abs/2010.00527v1)
- Authors: Bryan T. G. Lau, Gerald Knizia, Timothy C. Berkelbach
- Published: 2020-10-01 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #22 · Score: 0.0256
- Topics: Batteries, Catalysis, Superconductors

## Abstract

Compared to common density functionals, ab initio wave function methods can provide greater reliability and accuracy, which could prove useful when modeling adsorbates or defects of otherwise periodic systems. However, the breaking of translational symmetry necessitates large supercells that are often prohibitive for correlated wave function methods. As an alternative, we introduce the regional embedding approach, which enables correlated wave function treatments of only a target fragment of interest through small, fragment-localized orbital spaces constructed using a simple overlap criterion. Applications to the adsorption of water on lithium hydride, hexagonal boron nitride, and graphene substrates show that regional embedding combined with focal point corrections can provide converged CCSD(T) (coupled cluster) adsorption energies with very small fragment sizes.

## Summary (pipeline, original wording)

- **Problem:** However, the breaking of translational symmetry necessitates large supercells that are often prohibitive for correlated wave function methods.
- **Method:** As an alternative, we introduce the regional embedding approach, which enables correlated wave function treatments of only a target fragment of interest through small, fragment-localized orbital spaces constructed using a simple overlap criterion.
- **Key result:** Applications to the adsorption of water on lithium hydride, hexagonal boron nitride, and graphene substrates show that regional embedding combined with focal point corrections can provide converged CCSD(T) (coupled cluster) adsorption energies with very small fragment sizes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, the breaking of translational symmetry necessitates large supercells that are often prohibitive for correlated wave function methods.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2010.00527v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: As an alternative, we introduce the regional embedding approach, which enables correlated wave function treatments of only a target fragment of interest through small, fragment-localized orbital spaces constructed using 
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
