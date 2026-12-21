# Quantum master equations for excitation energy transfer: the bath-state ansatz approach

- Paper: [2612.30521](https://arxiv.org/abs/2612.30521v1)
- Authors: Matteo Bruschi, Tomáš Mančal
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.2741
- Topics: Composites

## Abstract

Quantum master equations are the standard tool for describing excitation energy transfer, providing both an efficient simulation strategy and an intuitive interpretative framework. Their derivation typically relies on the projection-operator technique, whose formalism allows only limited control over the approximations on the bath evolution. In this work, we develop an alternative approach, based on a formal decomposition of the total density matrix, that provides direct control over the extent of such approximations. By partitioning the Hamiltonian into reference and interaction parts, we derive an exact time-nonlocal quantum master equation in an arbitrary basis. Then, introducing a bath-state ansatz, we explicitly describe the approximate bath evolution and evaluate the tensors using cumulant expansion. Through the simultaneous perturbative treatment of the resonance coupling and the system-bath interaction, the method generalizes standard excitation energy transfer theories, namely Förster and modified Redfield theories, to both population and coherence dynamics, while accounting for non-equilibrium bath, non-secular, and coherent initial-condition effects.

## Summary (pipeline, original wording)

- **Problem:** Quantum master equations are the standard tool for describing excitation energy transfer, providing both an efficient simulation strategy and an intuitive interpretative framework.
- **Method:** In this work, we develop an alternative approach, based on a formal decomposition of the total density matrix, that provides direct control over the extent of such approximations.
- **Key result:** Through the simultaneous perturbative treatment of the resonance coupling and the system-bath interaction, the method generalizes standard excitation energy transfer theories, namely Förster and modified Redfield theories, to both population and coherence dynamics, while accounting for non-equilibrium bath, non-secular, and coherent initial-condition effects.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30521v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: efficient, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we develop an alternative approach, based on a formal decomposition of the total density matrix, that provides direct control over the extent of such approximations.; By partitioning the Hamiltonian into reference and interaction parts, we derive an exact time-nonlocal quantum master equation in an arbitrary basis.; Then, introducing a bath-state ansatz, we explicitly describe the approximate bath evolution and evaluate the tensors using cumulant expansion.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
