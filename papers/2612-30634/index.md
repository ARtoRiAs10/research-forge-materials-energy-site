# Density functional perturbation theory for meta-GGA functionals: commensurate and incommensurate perturbations

- Paper: [2612.30634](https://arxiv.org/abs/2612.30634v1)
- Authors: Ben Durham, Matt Probert, Phil Hasnip
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #14 · Score: 0.2954
- Topics: Thermal Materials, Solar/PV

## Abstract

Meta-generalised gradient approximations (meta-GGAs) substantially improve the accuracy of semi-local density functional theory at modest additional cost, but their dependence on the orbital kinetic energy density makes the exchange-correlation potential a non-multiplicative operator and adds a kinetic-energy-density term to the pseudopotential. Both must be differentiated consistently in density functional perturbation theory (DFPT). We present a general derivation of the additional terms that meta-GGAs introduce into DFPT for a generic perturbation, covering perturbations that are commensurate with the periodic cell and incommensurate (Bloch-wave) perturbations. For a plane-wave pseudopotential formulation we give the first-order densities and kinetic energy density, the first-order Hamiltonian, the Sternheimer equation, and the variational and non-variational second-order energy expressions, in a form independent of the particular perturbation; expressions specific to atomic displacements, applied electric fields, and strain are given in the Supplemental Material. The method, implemented in the CASTEP code, is verified against finite differences with the r2SCAN functional, for the elastic constants, internal-strain tensor and phonons at incommensurate wave-vectors of silicon, and for the zone-centre phonons, Born effective charges and elastic and piezoelectric constants of wurtzite AlN. Compared with experiment, r2SCAN improves on PBE for the elastic constants of silicon and AlN. We then apply the method to rhombohedral BaTiO$_3$, including its full phonon dispersion, where r2SCAN gives a structure closer to experiment than PBE, and elastic and dielectric constants in good agreement with an independent r2SCAN calculation

## Summary (pipeline, original wording)

- **Problem:** Meta-generalised gradient approximations (meta-GGAs) substantially improve the accuracy of semi-local density functional theory at modest additional cost, but their dependence on the orbital kinetic energy density makes the exchange-correlation potential a non-multiplicative operator and adds a kinetic-energy-density term to the pseudopotential.
- **Method:** We present a general derivation of the additional terms that meta-GGAs introduce into DFPT for a generic perturbation, covering perturbations that are commensurate with the periodic cell and incommensurate (Bloch-wave) perturbations.
- **Key result:** Meta-generalised gradient approximations (meta-GGAs) substantially improve the accuracy of semi-local density functional theory at modest additional cost, but their dependence on the orbital kinetic energy density makes the exchange-correlation potential a non-multiplicative operator and adds a kinetic-energy-density term to the pseudopotential.
- **Claimed novelty:** For a plane-wave pseudopotential formulation we give the first-order densities and kinetic energy density, the first-order Hamiltonian, the Sternheimer equation, and the variational and non-variational second-order energy expressions, in a form independent of the particular perturbation; expressions specific to atomic displacements, applied electric fields, and strain are given in the Supplemental
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $_3$
- **Source:** https://arxiv.org/abs/2612.30634v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a general derivation of the additional terms that meta-GGAs introduce into DFPT for a generic perturbation, covering perturbations that are commensurate with the periodic cell and incommensurate (Bloch-wave) p; For a plane-wave pseudopotential formulation we give the first-order densities and kinetic energy density, the first-order Hamiltonian, the Sternheimer equation, and the variational and non-variational second-order energ; The method, implemented in the CASTEP code, is verified against finite differences with the r2SCAN functional, for the elastic constants, internal-strain tensor and phonons at incommensurate wave-vectors of silicon, and ; We then apply the method to rhombohedral BaTiO$_3$, including its full phonon dispersion, where r2SCAN gives a structure closer to experiment than PBE, and elastic and dielectric constants in good agreement with an indep
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
