# Quantifying numerical uncertainty in lattice thermal conductivity predictions

- Paper: [2612.47824](https://arxiv.org/abs/2612.47824v1)
- Authors: Xinglei Zhao, Zeyu Liu
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Reliable first-principles predictions of lattice thermal conductivity require quantifying numerical uncertainty, yet a single reported value hides sensitivity to computational settings. Harmonic, anharmonic, and transport parameters can jointly affect predictions, but the cost of first-principles calculations makes multiparameter scans impractical. Convergence tests therefore vary one parameter at a time, leaving joint and separate contributions unquantified. We introduce a multivariate numerical uncertainty quantification framework coupling density functional perturbation theory, a fine-tuned machine-learning interatomic potential, and a single phonon Boltzmann transport equation solver. Using stratified sampling and Gaussian-process surrogates over a constrained feasible domain, we propagate joint parameter variations into full 300 K thermal conductivity distributions for silicon (Si), wurtzite gallium nitride (GaN), and metallic θ-phase tantalum nitride (θ-TaN). Numerical settings alone yield coefficients of variation of 7.1%, 14.8%, and 20.2%, respectively, with a pronounced high-conductivity tail in GaN. Conditional variance indicators separate main and pairwise effects, identifying the third-order cutoff as a common major source alongside material-specific transport mesh, broadening, and linear-response sensitivities. Mapping joint samples to common transport settings lowers the standard deviation by about 24% for Si and 22% for θ-TaN while leaving GaN nearly unchanged, isolating force-constant uncertainty from transport integration. Together with quantified surrogate and cross-stage correction errors, the framework turns convergence testing into an uncertainty budget that guides pure-DFT calculations.

## Summary (pipeline, original wording)

_No summary generated._
