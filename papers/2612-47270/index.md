# Physics-informed learning of molecular mechanics force fields from first principles

- Paper: [2612.47270](https://arxiv.org/abs/2612.47270v1)
- Authors: Berkay Günes, Leif Seute, Jigyasa Nigam, Frauke Gräter
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Classical force fields (FFs) are the workhorse for large-scale simulations. They are defined by parameters such as partial charges, Lennard-Jones (LJ) radii and well depths, and atom-type dependent constants describing bonded interactions. Machine learning (ML) has further improved the accuracy of FFs by predicting bonded parameters from molecular environments, but these are typically combined with empirical nonbonded parameters, which limits the accuracy and transferability of MLFFs. Learning both bonded and nonbonded parameters simultaneously from quantum-mechanical (QM) reference data is challenging because different parameter combinations can reproduce similar energy surfaces but encode different physical interactions, thus compromising transferability. In this work, we introduce graFFa which learns bonded and nonbonded interactions simultaneously from ab initio reference data, and show how physically motivated regularization can resolve the parameter non-uniqueness. We show that our model can be efficiently adapted to solvation environments through physics-informed corrections on parsimonious reference data. The resulting model recovers accurate electric response observables and statistical properties, including hydration free energies of the FreeSolv benchmark, reproduces experimental backbone NMR couplings of small peptides, and transfers to large biomolecules such as proteins.

## Summary (pipeline, original wording)

_No summary generated._
