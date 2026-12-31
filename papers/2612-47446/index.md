# Neural potential functional theory for self-consistent electron densities, energies, and forces without orbitals

- Paper: [2612.47446](https://arxiv.org/abs/2612.47446v1)
- Authors: Danish Khan, Miguel Nouman, Sandeep Sharma
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We introduce neural potential functional theory (NeuralPFT), an orbital-free framework for spin-polarized electronic structure at sub-quadratic scaling. An equivariant transformer learns the sum of occupied Kohn-Sham (KS) eigenvalues as a scalar functional of the KS spin potentials, and its functional derivative gives the spin density at each self-consistent field (SCF) step. Adding Hartree and exchange-correlation corrections to this sum gives a variational total-energy functional that is stationary at self-consistency, allowing evaluation of forces and dipole moments without computing the density response. On closed-shell organic molecules, NeuralPFT consistently converges within approximately ten SCF iterations, achieving substantially lower energy and density errors than a learned orbital-free density functional which remains variationally unstable at the same training set size. Across closed and open-shell organic molecules, NeuralPFT reduces errors in obtained spin-gaps, ionization potentials, electron affinities and fundamental gaps by 41-58% over the most competitive direct energy prediction models. Depending on initialization and spin constraints, it recovers restricted, triplet and broken-symmetry solutions similar to unrestricted DFT calculations in carbenes. In addition, NeuralPFT captures long-range charge redistribution upon protonation of carbon chains and generalizes to external electric fields unseen during training. Compared to a state-of-the-art polarizable machine learning potential trained on the same zero-field geometries, NeuralPFT achieves 73-90% lower errors in field-induced energy and force changes, dipole moments and polarizabilities. Learning from SCF trajectories also allows us to fine-tune the second-order response without Hessians at zero-fields, reducing NeuralPFT's finite-field dipole and polarizability errors by a further 48% each.

## Summary (pipeline, original wording)

_No summary generated._
