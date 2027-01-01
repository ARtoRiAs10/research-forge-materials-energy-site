# Low-rank tensor decomposition of the electron-phonon vertex in the Wannier representation

- Paper: [2612.49177](https://arxiv.org/abs/2612.49177v1)
- Authors: Davide Patricelli, Samuel Recker, Cesare Franchini
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

First-principles calculations of electron-phonon interactions rely on interpolating the electron-phonon vertex from coarse to fine momentum grids in the Wannier representation, a step whose memory and cost limit the calculation of transport, superconductivity and polarons. In this representation the vertex has an intrinsic low-rank structure, rooted in the localization of the Wannier functions and of the deformation potential, which allows it to be compressed and its interpolation to be accelerated. Existing schemes based on the singular value decomposition (SVD) exploit this structure separately for each triplet of orbitals and atomic displacement, treating the tensor as a collection of independent matrices. Here we introduce a tensor representation in real space, based on the Tucker decomposition, in which a single pair of lattice-vector bases is shared by all orbitals and displacements and the coupling is carried by a small core tensor. The factorization is deterministic, has an exactly known reconstruction error, and replaces the vertex in standard interpolation workflows without further changes. For silicon, lead and magnesium diboride, at fixed reconstruction error it requires 2-7 times less memory and, for momenta evaluated on demand, interpolates 1.6-3.6 times faster than the SVD, with comparable accuracy for the superconducting properties and a lower one for the hole mobility of silicon; at equal cost, it is equally or more accurate for all the observables considered. In a diagrammatic Monte Carlo calculation of the electron polaron in LiF, at fixed reconstruction error the Tucker representation increases the on-demand sampling rate by a factor of 3.3 over the SVD and uses a quarter of the memory for the short-range factors, and both reproduce the polaron energy of the uncompressed vertex within 1%.

## Summary (pipeline, original wording)

_No summary generated._
