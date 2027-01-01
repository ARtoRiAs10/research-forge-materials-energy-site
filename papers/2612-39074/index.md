# When does the density functional matter for the microstructure? Si diffusion in Al from first principles, propagated through a phase-field model of Si precipitation

- Paper: [2612.39074](https://arxiv.org/abs/2612.39074v1)
- Authors: Seifallah Elfetni
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.3558
- Topics: Composites, ML Interatomic Potentials

## Abstract

Diffusion coefficients from density functional theory (DFT) depend exponentially on the exchange-correlation functional, yet this dependence is rarely followed into a predicted microstructure. We compute the Si impurity diffusivity in fcc Al with the five-frequency model and two functionals, PBE and PBEsol. Both data sets enter a published Kim-Kim-Suzuki phase-field model of Si precipitation in laser powder bed fused AlSi10Mg heated from 400 to 700 K. The two diffusivities differ by a factor of 27 at 500 K. Precipitation hardly notices: the functional moves the temperature at which the matrix has lost half of its excess Si by less than 5 K, whereas a threefold interface mobility or the absence of quenched-in vacancies moves it by about 20 K. Coarsening above 600 K reverses this order: with PBEsol, 45% more interface remains at 700 K than with PBE, or 22% when the thin-interface correction of the model is not enlarged by its calibration. One length explains both regimes: the thickness of matrix whose diffusion resistance equals that of the interface reaction. While it is much larger than the distances between the precipitates, the interface reaction screens the diffusivity. It follows from the model inputs before any simulation and shows where better diffusion data are worth their cost. The diffusion prefactors rest on an assumed attempt frequency, and the simulations are two-dimensional.

## Summary (pipeline, original wording)

- **Problem:** Diffusion coefficients from density functional theory (DFT) depend exponentially on the exchange-correlation functional, yet this dependence is rarely followed into a predicted microstructure.
- **Method:** We compute the Si impurity diffusivity in fcc Al with the five-frequency model and two functionals, PBE and PBEsol.
- **Key result:** Both data sets enter a published Kim-Kim-Suzuki phase-field model of Si precipitation in laser powder bed fused AlSi10Mg heated from 400 to 700 K.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** The diffusion prefactors rest on an assumed attempt frequency, and the simulations are two-dimensional.
- **Limitations:** Coarsening above 600 K reverses this order: with PBEsol, 45% more interface remains at 700 K than with PBE, or 22% when the thin-interface correction of the model is not enlarged by its calibration.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.39074v1
- **Key numbers:**
  - 400 reported value — Both data sets enter a published Kim-Kim-Suzuki phase-field model of Si precipitation in laser powder bed fused AlSi10Mg heated from 400 to 700 K. (source: https://arxiv.org/abs/2612.39074v1)
  - 700 reported value (K) — Both data sets enter a published Kim-Kim-Suzuki phase-field model of Si precipitation in laser powder bed fused AlSi10Mg heated from 400 to 700 K. (source: https://arxiv.org/abs/2612.39074v1)
  - 27 reported value — The two diffusivities differ by a factor of 27 at 500 K. (source: https://arxiv.org/abs/2612.39074v1)
  - 500 reported value (K) — The two diffusivities differ by a factor of 27 at 500 K. (source: https://arxiv.org/abs/2612.39074v1)
  - 5 reported value (K) — Precipitation hardly notices: the functional moves the temperature at which the matrix has lost half of its excess Si by less than 5 K, whereas a threefold interface mobility or the absence of quenche (source: https://arxiv.org/abs/2612.39074v1)
  - 20 reported value (K) — Precipitation hardly notices: the functional moves the temperature at which the matrix has lost half of its excess Si by less than 5 K, whereas a threefold interface mobility or the absence of quenche (source: https://arxiv.org/abs/2612.39074v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We compute the Si impurity diffusivity in fcc Al with the five-frequency model and two functionals, PBE and PBEsol.; The two diffusivities differ by a factor of 27 at 500 K.; Precipitation hardly notices: the functional moves the temperature at which the matrix has lost half of its excess Si by less than 5 K, whereas a threefold interface mobility or the absence of quenched-in vacancies moves; Coarsening above 600 K reverses this order: with PBEsol, 45% more interface remains at 700 K than with PBE, or 22% when the thin-interface correction of the model is not enlarged by its calibration.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
