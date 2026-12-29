# SALMONpy: A modular platform for light-matter simulations and AI-assisted research

- Paper: [2612.44449](https://arxiv.org/abs/2612.44449v1)
- Authors: Tomohito Otobe, Mizuki Tani, Shunsuke Yamada, Takeshi Iwasa
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

SALMONpy is a Python platform for coupling macroscopic electromagnetic propagation to microscopic electron dynamics. It combines dispersive dielectric models and real-time time-dependent density functional theory (RT-TDDFT) in a common finite-difference time-domain (FDTD) domain and also provides second-order nonlinear dielectric models. Each TDDFT region can use its own electronic grid, exchange-correlation functional, and Message Passing Interface (MPI) allocation. Coupled simulations can restart from checkpoints on a different MPI layout. We demonstrate two forms of bidirectional coupling. In a dispersive multilayer cavity, a single silicon site treated with HSE06 RT-TDDFT receives the vector potential from FDTD and supplies the charge-current density as an FDTD source. For acetylene near a gold ellipsoid, spatially varying electric and magnetic fields enter the molecular Hamiltonian, and the time derivative of the induced dipole supplies the FDTD source current. Subtracting the direct vacuum dipole field isolates the structure-mediated electric field, whose largest component in the molecular region is 5.12 x 10^-5 of the peak incident field. An adapter also demonstrates time-step exchange with the all-electron code exciting. A machine-readable task catalog and workflow documentation enable AI coding assistants to combine existing modules and propose observables, convergence tests, and numerical settings. Researchers assess these proposals, and a research harness links their decisions to audited inputs.

## Summary (pipeline, original wording)

_No summary generated._
