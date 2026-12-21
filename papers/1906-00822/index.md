# Functional extrapolations to tame unbound anions in density-functional theory calculations

- Paper: [1906.00822](https://arxiv.org/abs/1906.00822v1)
- Authors: Francesco Nattino, Céline Dupont, Nicola Marzari, Oliviero Andreussi
- Published: 2019-06-03 · Venue: J. Chem. Theory Comput. 11, 6313-6322 (2019)
- Citations: 0 (0 influential)
- Rank: #18 · Score: 0.0309
- Topics: ML Interatomic Potentials

## Abstract

Standard flavors of density-functional theory (DFT) calculations are known to fail in describing anions, due to large self-interaction errors. The problem may be circumvented by using localized basis sets of reduced size, leaving no variational flexibility for the extra electron to delocalize. Alternatively, a recent approach exploiting DFT evaluations of total energies on electronic densities optimized at the Hartree-Fock (HF) level has been reported, showing that the self-interaction-free HF densities are able to lead to an improved description of the additional electron, returning affinities in close agreement with the experiments. Nonetheless, such an approach can fail when the HF densities are too inaccurate. Here, an alternative approach is presented, in which an embedding environment is used to stabilize the anion in a bound configuration. Similarly to the HF case, when computing total energies at the DFT level on these corrected densities, electron affinities in very good agreement with experiments can be recovered. The effect of the environment can be evaluated and removed by an extrapolation of the results to the limit of vanishing embedding. Moreover, the approach can be easily applied to DFT calculations with delocalized basis sets, e.g. plane-waves, for which alternative approaches are either not viable or more computationally demanding. The proposed extrapolation strategy can be thus applied also to extended systems, as often studied in condensed-matter physics and materials science, and we illustrate how the embedding environment can be exploited to determine the energy of an adsorbing anion - here a chloride ion on a metal surface - whose charge configuration would be incorrectly predicted by standard density functionals.

## Summary (pipeline, original wording)

- **Problem:** The problem may be circumvented by using localized basis sets of reduced size, leaving no variational flexibility for the extra electron to delocalize.
- **Method:** The problem may be circumvented by using localized basis sets of reduced size, leaving no variational flexibility for the extra electron to delocalize.
- **Key result:** The problem may be circumvented by using localized basis sets of reduced size, leaving no variational flexibility for the extra electron to delocalize.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Standard flavors of density-functional theory (DFT) calculations are known to fail in describing anions, due to large self-interaction errors.; Nonetheless, such an approach can fail when the HF densities are too inaccurate.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/1906.00822v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The problem may be circumvented by using localized basis sets of reduced size, leaving no variational flexibility for the extra electron to delocalize.; The effect of the environment can be evaluated and removed by an extrapolation of the results to the limit of vanishing embedding.; The proposed extrapolation strategy can be thus applied also to extended systems, as often studied in condensed-matter physics and materials science, and we illustrate how the embedding environment can be exploited to de
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
