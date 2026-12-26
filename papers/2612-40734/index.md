# Bulk chirality index from the first-moment sum rule of natural circular dichroism

- Paper: [2612.40734](https://arxiv.org/abs/2612.40734v1)
- Authors: Asier Zabalo, Fernando Gómez-Ortiz, Eric Bousquet
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #24 · Score: 0.3253
- Topics: Batteries

## Abstract

We present a bulk chirality index that is formally defined as the pseudoscalar part of the first-order-in-$\mathbf{q}$ contribution to the second cumulant of the current density, where $\mathbf{q}$ is the wave vector. It is a time-reversal-even ground-state property that changes sign under improper symmetry operations and is related, through the fluctuation-dissipation theorem, to the frequency-weighted integral of the natural circular dichroism. In periodic crystals and within the Kohn-Sham approximation, it is expressed exclusively in terms of ground-state wave functions and their momentum-space gradients, together with those of the Hamiltonian, and contains both orbital and spin contributions. The orbital part is a purely two-body object that vanishes in one-electron systems. The spin part contains a one-body term, related to the electron chirality $\langle \boldsymbolσ\cdot\mathbf{p}\rangle$ used elsewhere, and a two-body term, both of which vanish in nonmagnetic systems unless spin-orbit coupling is present. In the molecular limit, it reduces to the chirality index of Hansen and Caldwell, i.e., the correlation between the total velocity and the total angular momentum of the system. We have implemented this chirality index within the Kohn-Sham approximation in a custom version of the open-source \textsc{abinit} package and applied it to several molecules and crystals, including trigonal selenium, for which the spin contribution is opposite in sign and about 1\% of the total.

## Summary (pipeline, original wording)

- **Problem:** We present a bulk chirality index that is formally defined as the pseudoscalar part of the first-order-in-$\mathbf{q}$ contribution to the second cumulant of the current density, where $\mathbf{q}$ is the wave vector.
- **Method:** We present a bulk chirality index that is formally defined as the pseudoscalar part of the first-order-in-$\mathbf{q}$ contribution to the second cumulant of the current density, where $\mathbf{q}$ is the wave vector.
- **Key result:** In the molecular limit, it reduces to the chirality index of Hansen and Caldwell, i.e., the correlation between the total velocity and the total angular momentum of the system.
- **Claimed novelty:** We present a bulk chirality index that is formally defined as the pseudoscalar part of the first-order-in-$\mathbf{q}$ contribution to the second cumulant of the current density, where $\mathbf{q}$ is the wave vector.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbf{q}$; $\mathbf{q}$; $\langle \boldsymbolσ\cdot\mathbf{p}\rangle$
- **Source:** https://arxiv.org/abs/2612.40734v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present a bulk chirality index that is formally defined as the pseudoscalar part of the first-order-in-$\mathbf{q}$ contribution to the second cumulant of the current density, where $\mathbf{q}$ is the wave vector.; We have implemented this chirality index within the Kohn-Sham approximation in a custom version of the open-source \textsc{abinit} package and applied it to several molecules and crystals, including trigonal selenium, fo
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
