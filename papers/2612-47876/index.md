# Quantum hyperspin Hall insulator

- Paper: [2612.47876](https://arxiv.org/abs/2612.47876v1)
- Authors: Yang Liu, Cong Yang, Shihao Zhang
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3146
- Topics: ML Interatomic Potentials

## Abstract

Altermagnets are compensated magnets whose bands are spin split although the net magnetization vanishes. The topological phases proposed for them rely on a conserved spin component that spin-orbit coupling destroys. In a hyperspin altermagnet the conserved quantity is instead a hyperspin, the direct sum of the spin operators of the two magnetic subsystems. It labels the bands much as a spin does, while the physical spin precesses and is not quantized. We show that the four-band Hamiltonian splits, for arbitrary hoppings, into two two-level blocks labelled by the hyperspin projection. The Berry curvature of each block follows in closed form from a single unit vector, and an antiunitary operation squaring to minus one forces the two blocks to carry opposite Chern numbers while protecting a $\mathbb{Z}_2$ invariant. The charge Hall conductance, being the sum of the two Chern numbers, vanishes identically. The difference, the hyperspin Chern number, quantizes a magnetic moment current and, at a termination that preserves the symmetry, produces a helical edge with conductance $2e^{2}/h$. For a minimal square-lattice model the phase boundary is obtained in closed form. The mechanism requires only a coplanar noncollinear magnet with a conserved hyperspin, which makes the topological phase accessible in a broad class of compensated magnets.

## Summary (pipeline, original wording)

- **Problem:** Altermagnets are compensated magnets whose bands are spin split although the net magnetization vanishes.
- **Method:** We show that the four-band Hamiltonian splits, for arbitrary hoppings, into two two-level blocks labelled by the hyperspin projection.
- **Key result:** The Berry curvature of each block follows in closed form from a single unit vector, and an antiunitary operation squaring to minus one forces the two blocks to carry opposite Chern numbers while protecting a $\mathbb{Z}_2$ invariant.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbb{Z}_2$; $2e^{2}/h$
- **Source:** https://arxiv.org/abs/2612.47876v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization)
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We show that the four-band Hamiltonian splits, for arbitrary hoppings, into two two-level blocks labelled by the hyperspin projection.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
