# Orbital-optimized SU(2) spin-adapted quantum-selected configuration interaction for transition-metal clusters

- Paper: [2612.47342](https://arxiv.org/abs/2612.47342v1)
- Authors: Hampus Brunander, Emanuele Ricci, Werner Dobrautz
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Transition-metal clusters are important targets for quantum computing, since their strongly correlated electrons and energetically close spin states challenge classical methods. Quantum-selected configuration interaction (QSCI), or sample-based quantum diagonalization, diagonalizes the electronic Hamiltonian classically in a subspace of Slater determinants sampled on a quantum device. These determinants are generally not spin eigenfunctions, and the resulting states can be spin-contaminated. We develop a fully spin-adapted QSCI, which uses the graphical unitary group approach to diagonalize the Hamiltonian in all configuration state functions (CSFs) of the target spin on the sampled configurations. With a new socket interface, spin-adapted QSCI and other quantum solvers can serve as the active-space solver in complete active space self-consistent field (CASSCF) calculations with the open-source quantum chemistry code OpenMolcas. We sample Krylov states and randomized time evolutions (SqDRIFT) for N$_2$ and an iron-sulfur dimer. For N$_2$, the CSF subspace is up to 34 times smaller at equal error than the determinant subspace commonly used in QSCI. For the iron-sulfur dimer, the CSF subspace converges to the singlet ground state, while the determinant subspace remains spin-contaminated. From the same samples, we construct the CSF subspaces of all other spins and extract the magnetic exchange coupling $J$ from their energies. With an active space of 22 electrons in 16 orbitals, SqDRIFT samples from an IBM quantum processor reproduce $J$ from an exact classical calculation to within 7%. In CASSCF, the orbital optimization nearly doubles $J$, which our method with SqDRIFT samples reproduces to about 1%.

## Summary (pipeline, original wording)

_No summary generated._
