# A universal model for quasiparticle electronic structure

- Paper: [2612.50927](https://arxiv.org/abs/2612.50927v1)
- Authors: Si-Yu Wang, Xin-Gao Gong, Ji-Hui Yang
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #34 · Score: 0.3166
- Topics: ML Interatomic Potentials, Composites

## Abstract

Universal machine-learning models extend the reach of density functional theory (DFT) across chemical space, yet inherit the limitations of its exchange-correlation approximations. Even a perfect reproduction of semilocal DFT can yield inaccurate band gaps and carrier effective masses or misclassify semiconductors as metals. The GW approximation can correct these errors, but its nonlocal, energy-dependent self-energy varies with each crystal's electronic structure and screening. Here we show that a single model, UniQSENet, can learn this many-body operator in real space. Our two-stage approach uses the one-particle density matrix and refines the learned operator with a static correction jointly constrained by real-space GW self-energies and quasiparticle energies. These steps reduce the mean absolute band-gap error by about 60% relative to the baseline. Learned features and electronic wavefunctions guide low-rank adaptive quadrature for quasiparticle corrections without material-specific tuning. Our one-shot GW dataset covers 17,169 three-dimensional crystals spanning 64 elements. Across 1,062 unseen crystals, the median relative Frobenius error in self-energies is 1.44% and the mean absolute error in quasiparticle energies is 81.2 meV. For the 363 semiconductors identified by semilocal DFT, the mean absolute band-gap error is 112.3 meV. The model also captures renormalization factors and effective masses and generalizes to much larger crystals. UniQSENet delivers GW-level quasiparticle electronic structure at a computational cost comparable to that of semilocal DFT, enabling us to screen over 24,000 non-magnetic materials listed as metals in the Materials Project. Of these, 200 are predicted to exhibit quasiparticle gaps of at least 0.10 eV. First-principles GW calculations confirm band separation at the predicted band-edge wavevectors in 44 of 47 candidates excluded from training.

## Summary (pipeline, original wording)

- **Problem:** Universal machine-learning models extend the reach of density functional theory (DFT) across chemical space, yet inherit the limitations of its exchange-correlation approximations.
- **Method:** Here we show that a single model, UniQSENet, can learn this many-body operator in real space.
- **Key result:** These steps reduce the mean absolute band-gap error by about 60% relative to the baseline.
- **Claimed novelty:** First-principles GW calculations confirm band separation at the predicted band-edge wavevectors in 44 of 47 candidates excluded from training.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Universal machine-learning models extend the reach of density functional theory (DFT) across chemical space, yet inherit the limitations of its exchange-correlation approximations.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.50927v1
- **Key numbers:**
  - 60 reported value (%) — These steps reduce the mean absolute band-gap error by about 60% relative to the baseline. (source: https://arxiv.org/abs/2612.50927v1)
  - 17 reported value — Our one-shot GW dataset covers 17,169 three-dimensional crystals spanning 64 elements. (source: https://arxiv.org/abs/2612.50927v1)
  - 169 reported value — Our one-shot GW dataset covers 17,169 three-dimensional crystals spanning 64 elements. (source: https://arxiv.org/abs/2612.50927v1)
  - 64 reported value — Our one-shot GW dataset covers 17,169 three-dimensional crystals spanning 64 elements. (source: https://arxiv.org/abs/2612.50927v1)
  - 062 reported value — Across 1,062 unseen crystals, the median relative Frobenius error in self-energies is 1.44% and the mean absolute error in quasiparticle energies is 81.2 meV. (source: https://arxiv.org/abs/2612.50927v1)
  - 1.44 reported value (%) — Across 1,062 unseen crystals, the median relative Frobenius error in self-energies is 1.44% and the mean absolute error in quasiparticle energies is 81.2 meV. (source: https://arxiv.org/abs/2612.50927v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we show that a single model, UniQSENet, can learn this many-body operator in real space.; Our two-stage approach uses the one-particle density matrix and refines the learned operator with a static correction jointly constrained by real-space GW self-energies and quasiparticle energies.; These steps reduce the mean absolute band-gap error by about 60% relative to the baseline.; For the 363 semiconductors identified by semilocal DFT, the mean absolute band-gap error is 112.3 meV.; First-principles GW calculations confirm band separation at the predicted band-edge wavevectors in 44 of 47 candidates excluded from training.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
