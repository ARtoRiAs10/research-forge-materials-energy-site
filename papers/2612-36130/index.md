# FEM simulations of large-strain viscoplastic flow and strain-induced phase transformation under high pressure in a dynamic rotational diamond anvil cell

- Paper: [2612.36130](https://arxiv.org/abs/2612.36130v1)
- Authors: Aniket Singh, Achyut Dhar, Valery I. Levitas
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #48 · Score: 0.2962
- Topics: Batteries

## Abstract

The goal of the paper is to present the first model, finite element method algorithms, and simulations for the severe viscoplastic deformations and phase transformations (PTs) under high pressure in a dynamic rotational diamond anvil cell (dRDAC) to support ongoing experimental efforts. A simple generalization of the model for coupled viscoplastic strain and strain-induced PTs for a high-strain-rate process is suggested and specified for the $α$-$ω$ PT in Zr. The model involves finite elastic, plastic, and transformational strains, nonlinear elasticity, pressure-, plastic strain rate-, and volume fraction of $ω$-Zr-dependent yield strength, and plastic strain-governed and pressure- and strain rate-dependent PT kinetics. Deformations of diamonds are described by the fourth-order elastic energy with cubic symmetry. The key computational challenge was to find an expression for the consistent tangent moduli for the sample, which was done using two different methods. Contact conditions included complete adhesion along the diamond culet and Coulomb friction on the variable contact area between the sample and the conical region of the diamond. Viscoplastic solutions are obtained for dynamic torsion under constant force without PT and with PT, and with strain-rate-independent and strain-rate-dependent kinetics. Complex redistributions of the friction stress components, pressure, equivalent plastic strain, strain rate, yield strength, and volume fraction of $ω$-Zr are obtained and analyzed. Viscoplastic and frictional heating produce a small temperature increase, proving that a dRDAC offers a unique opportunity for high-strain-rate testing under high pressure at practically constant temperature. The obtained results develop intuition for planning and analyzing experimental results and will be used for iterative experimental/computational development of corresponding models.

## Summary (pipeline, original wording)

- **Problem:** The key computational challenge was to find an expression for the consistent tangent moduli for the sample, which was done using two different methods.
- **Method:** A simple generalization of the model for coupled viscoplastic strain and strain-induced PTs for a high-strain-rate process is suggested and specified for the $α$-$ω$ PT in Zr.
- **Key result:** Viscoplastic and frictional heating produce a small temperature increase, proving that a dRDAC offers a unique opportunity for high-strain-rate testing under high pressure at practically constant temperature.
- **Claimed novelty:** The goal of the paper is to present the first model, finite element method algorithms, and simulations for the severe viscoplastic deformations and phase transformations (PTs) under high pressure in a dynamic rotational diamond anvil cell (dRDAC) to support ongoing experimental efforts.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.36130v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: practical
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The goal of the paper is to present the first model, finite element method algorithms, and simulations for the severe viscoplastic deformations and phase transformations (PTs) under high pressure in a dynamic rotational ; Deformations of diamonds are described by the fourth-order elastic energy with cubic symmetry.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
