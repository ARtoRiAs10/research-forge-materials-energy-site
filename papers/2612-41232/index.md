# Discovery of Novel Second-Order Nonlinear Optical Materials via Ensemble Graph Neural Networks and First-Principles Calculations

- Paper: [2612.41232](https://arxiv.org/abs/2612.41232v1)
- Authors: Yomn Alkabakibi, Abudukadi Tudi, Artem R. Oganov
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.3054
- Topics: Thermal Materials, ML Interatomic Potentials, Superconductors

## Abstract

Functional second-order nonlinear optical (NLO) crystals require a delicate balance of multiple, often competing properties. While a large second-harmonic generation (SHG) coefficient and a wide band gap are fundamental requirements, practical NLO performance also depends critically on refractive index, birefringence and phase-matchability, as well as thermal stability. Achieving an optimal combination of these interdependent properties remains a significant challenge, further compounded by the computational cost of evaluating them from first principles. An eleven-member ensemble of Atomistic Line Graph Neural Network (ALIGNN) models, trained to predict the Kurtz-Perry (KP) coefficient, is used to screen the Alexandria database, and every prediction carries a confidence measure from the spread of the ensemble. The 67,619 stable non-centrosymmetric structures were divided into non-cubic and cubic subsets, and three ranks of Pareto fronts of predicted coefficient against band gap were built over the full and the high-confidence set of each. Crystal structures that overlap between the ensemble's training set and the fronts are reproduced to the ensemble's reported accuracy. Experimentally measured NLO crystals recovered by the fronts, including CdGeAs2, LiB3O5 and Ga4PbS7, are predicted close to their measured coefficients, and for materials whose SHG response had been computed before, such as LiHgPS4, Mg(AlTe2)2 and the nitride NaNbN2, the calculations add the HSE06 band gaps and birefringences that decide their usefulness. First-principles calculations confirm 23 front members never studied for SHG as promising infrared and ultraviolet NLO materials, among them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be(GaS2)2 (3.00 eV, 1.17 x AgGaS2), the tellurides In2HgTe4 and Cd(Ga3Te5)2 (1.39 and 1.31 eV, 11.9 and 8.6 x AgGaS2) and the oxyfluoride Na3NbOF6 (6.07 eV, 1.2 x KDP).

## Summary (pipeline, original wording)

- **Problem:** Achieving an optimal combination of these interdependent properties remains a significant challenge, further compounded by the computational cost of evaluating them from first principles.
- **Method:** While a large second-harmonic generation (SHG) coefficient and a wide band gap are fundamental requirements, practical NLO performance also depends critically on refractive index, birefringence and phase-matchability, as well as thermal stability.
- **Key result:** Achieving an optimal combination of these interdependent properties remains a significant challenge, further compounded by the computational cost of evaluating them from first principles.
- **Claimed novelty:** Achieving an optimal combination of these interdependent properties remains a significant challenge, further compounded by the computational cost of evaluating them from first principles.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Achieving an optimal combination of these interdependent properties remains a significant challenge, further compounded by the computational cost of evaluating them from first principles.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.41232v1
- **Key numbers:**
  - 67 reported value — The 67,619 stable non-centrosymmetric structures were divided into non-cubic and cubic subsets, and three ranks of Pareto fronts of predicted coefficient against band gap were built over the full and  (source: https://arxiv.org/abs/2612.41232v1)
  - 619 reported value — The 67,619 stable non-centrosymmetric structures were divided into non-cubic and cubic subsets, and three ranks of Pareto fronts of predicted coefficient against band gap were built over the full and  (source: https://arxiv.org/abs/2612.41232v1)
  - 23 reported value — First-principles calculations confirm 23 front members never studied for SHG as promising infrared and ultraviolet NLO materials, among them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be (source: https://arxiv.org/abs/2612.41232v1)
  - 3.79 reported value — First-principles calculations confirm 23 front members never studied for SHG as promising infrared and ultraviolet NLO materials, among them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be (source: https://arxiv.org/abs/2612.41232v1)
  - 0.76 reported value (x) — First-principles calculations confirm 23 front members never studied for SHG as promising infrared and ultraviolet NLO materials, among them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be (source: https://arxiv.org/abs/2612.41232v1)
  - 3.0 reported value — First-principles calculations confirm 23 front members never studied for SHG as promising infrared and ultraviolet NLO materials, among them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be (source: https://arxiv.org/abs/2612.41232v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: efficient, practical, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Achieving an optimal combination of these interdependent properties remains a significant challenge, further compounded by the computational cost of evaluating them from first principles.; Experimentally measured NLO crystals recovered by the fronts, including CdGeAs2, LiB3O5 and Ga4PbS7, are predicted close to their measured coefficients, and for materials whose SHG response had been computed before, such; First-principles calculations confirm 23 front members never studied for SHG as promising infrared and ultraviolet NLO materials, among them the nitride Na2HfWN4 (HSE06 gap 3.79 eV, 0.76 x AgGaS2), Be(GaS2)2 (3.00 eV, 1.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
