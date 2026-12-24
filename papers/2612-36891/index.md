# Explicit Long-Range Electrostatics in GRACE via Learned Born Effective Charges

- Paper: [2612.36891](https://arxiv.org/abs/2612.36891v1)
- Authors: Angela Rittsteuer, Anton Bochkarev, Tobias Hilpert, Bernhard Schmiedmayer, Ralf Drautz, Georg Kresse
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #42 · Score: 0.3119
- Topics: ML Interatomic Potentials, Batteries, Thermal Materials, Solar/PV

## Abstract

Accurately capturing long-range electrostatic interactions remains a persistent challenge for machine-learned interatomic potentials (MLIPs). We address this by augmenting the Graph Atomic Cluster Expansion (GRACE) architecture with an explicit long-range electrostatic contribution motivated by the connection between Born effective charges, dielectric screening, and the dipolar response of polar materials. The model represents the polarization through learned atom-centered contributions, from which Born effective charges are obtained by automatic differentiation and used as explicit training targets. The same learned quantities enter a reciprocal-space Ewald expression for the long-range energy. We evaluate the approach for solid and liquid NaCl, ZrO$_2$, H$_2$O, and the halide perovskite MAPbI$_3$. The explicit long-range model shows improved transferability to supercells substantially larger than those used for training, while short-range models exhibit a stronger degradation in accuracy. Including ab initio Born effective charges in the training data yields substantially more accurate Born effective charges than training the same long-range model on energies and forces alone. Finally, phonon calculations show that the increased effective range of a 2-layer GRACE model is insufficient to reproduce the nonanalytic longitudinal-optical and transverse-optical (LO-TO) splitting characteristic of polar materials near the Brillouin-zone center, whereas the explicit long-range model recovers this behavior. Phonons in polar materials, therefore, form an excellent test for long-range force fields.

## Summary (pipeline, original wording)

- **Problem:** Accurately capturing long-range electrostatic interactions remains a persistent challenge for machine-learned interatomic potentials (MLIPs).
- **Method:** We address this by augmenting the Graph Atomic Cluster Expansion (GRACE) architecture with an explicit long-range electrostatic contribution motivated by the connection between Born effective charges, dielectric screening, and the dipolar response of polar materials.
- **Key result:** We evaluate the approach for solid and liquid NaCl, ZrO$_2$, H$_2$O, and the halide perovskite MAPbI$_3$.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Accurately capturing long-range electrostatic interactions remains a persistent challenge for machine-learned interatomic potentials (MLIPs).
- **Datasets:** none
- **Equations (LaTeX):** $_2$; $_2$; $_3$
- **Source:** https://arxiv.org/abs/2612.36891v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We address this by augmenting the Graph Atomic Cluster Expansion (GRACE) architecture with an explicit long-range electrostatic contribution motivated by the connection between Born effective charges, dielectric screenin; The model represents the polarization through learned atom-centered contributions, from which Born effective charges are obtained by automatic differentiation and used as explicit training targets.; We evaluate the approach for solid and liquid NaCl, ZrO$_2$, H$_2$O, and the halide perovskite MAPbI$_3$.; Finally, phonon calculations show that the increased effective range of a 2-layer GRACE model is insufficient to reproduce the nonanalytic longitudinal-optical and transverse-optical (LO-TO) splitting characteristic of p
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
