# Reliability of universal machine-learning interatomic potentials for lattice thermal conductivity calculations

- Paper: [2612.49902](https://arxiv.org/abs/2612.49902v1)
- Authors: Zeyu Wang, Masato Ohnishi, Masatoshi Hanai, Wei Nong, Martin Hoffmann Petersen, Toyotaro Suzumura, Kedar Hippalgaonkar, Junichiro Shiomi
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.3090
- Topics: Thermal Materials, ML Interatomic Potentials

## Abstract

We develop auto-kappa-MLIP, an automated workflow that integrates universal machine-learning interatomic potentials (uMLIPs) into anharmonic lattice dynamics calculations, enabling efficient and systematic lattice thermal conductivity ($κ_L$) calculations for diverse crystalline materials. Taking DFT with the Perdew-Burke-Ernzerhof (PBE) functional as the reference, we compute the phonon transport properties of 293 materials with two representative uMLIPs, NequIP-OAM-XL and MACE-MPA-0. The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of 0.17, but only half of the materials are within 10% error, whereas MACE-MPA-0 gives a larger SRME of 0.37. Accurate calculation of $κ_L$ with uMLIPs therefore remains a challenge. A shell-by-shell comparison of the NequIP-OAM-XL force constants shows that the nearest-neighbour second-order (IFC2) and third-order (IFC3) interatomic force constants are both reproduced within about 4.5%. With increasing interaction distance, however, the IFC3 error grows much faster than the IFC2 error. A mode-resolved analysis on strongly anharmonic materials BiLaPd, AuCs and PbTe shows that NequIP-OAM-XL reproduces the phonon dispersions and the scattering phase space well, and that the $κ_L$ error originates from the scattering strength. Replacing only the IFC3 while keeping the IFC2 from DFT calculation changes $κ_L$ of these three materials by 14-20%. Our results provide quantitative guidance for the use of uMLIPs in thermal transport studies and indicate that future training should constrain both the harmonic dispersion and the third-order force constants.

## Summary (pipeline, original wording)

- **Problem:** Accurate calculation of $κ_L$ with uMLIPs therefore remains a challenge.
- **Method:** We develop auto-kappa-MLIP, an automated workflow that integrates universal machine-learning interatomic potentials (uMLIPs) into anharmonic lattice dynamics calculations, enabling efficient and systematic lattice thermal conductivity ($κ_L$) calculations for diverse crystalline materials.
- **Key result:** Taking DFT with the Perdew-Burke-Ernzerhof (PBE) functional as the reference, we compute the phonon transport properties of 293 materials with two representative uMLIPs, NequIP-OAM-XL and MACE-MPA-0.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Accurate calculation of $κ_L$ with uMLIPs therefore remains a challenge.; With increasing interaction distance, however, the IFC3 error grows much faster than the IFC2 error.
- **Datasets:** none
- **Equations (LaTeX):** $κ_L$; $κ_L$; $κ_L$
- **Source:** https://arxiv.org/abs/2612.49902v1
- **Key numbers:**
  - 293 reported value — Taking DFT with the Perdew-Burke-Ernzerhof (PBE) functional as the reference, we compute the phonon transport properties of 293 materials with two representative uMLIPs, NequIP-OAM-XL and MACE-MPA-0. (source: https://arxiv.org/abs/2612.49902v1)
  - 94 reported value (%) — The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of  (source: https://arxiv.org/abs/2612.49902v1)
  - 50 reported value (%) — The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of  (source: https://arxiv.org/abs/2612.49902v1)
  - 0.17 reported value — The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of  (source: https://arxiv.org/abs/2612.49902v1)
  - 10 reported value (%) — The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of  (source: https://arxiv.org/abs/2612.49902v1)
  - 0.37 reported value — The $κ_L$ calculated with NequIP-OAM-XL shows no systematic bias relative to DFT with PBE functional, with 94% of the materials within 50% error and a mean absolute symmetric relative error (SRME) of  (source: https://arxiv.org/abs/2612.49902v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We develop auto-kappa-MLIP, an automated workflow that integrates universal machine-learning interatomic potentials (uMLIPs) into anharmonic lattice dynamics calculations, enabling efficient and systematic lattice therma; Taking DFT with the Perdew-Burke-Ernzerhof (PBE) functional as the reference, we compute the phonon transport properties of 293 materials with two representative uMLIPs, NequIP-OAM-XL and MACE-MPA-0.; Replacing only the IFC3 while keeping the IFC2 from DFT calculation changes $κ_L$ of these three materials by 14-20%.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
