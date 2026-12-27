# NextHAM-V2: Accurate and Symmetry-Exact Hamiltonian Learning for Quantum Responses across the Periodic Table

- Paper: [2612.33916](https://arxiv.org/abs/2612.33916v1)
- Authors: Xinyang Pan, Shi Yin, Zujian Dai, Lixin He
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3104
- Topics: Composites

## Abstract

Machine-learned Hamiltonians can accelerate electronic-structure calculations, but accurate real-space Hamiltonian matrix elements alone do not guarantee reliable predictions of quantum responses. We introduce NextHAM-V2, a physics-informed Transformer that embeds inversion parity into local-frame $SO(2)$ operators. This establishes a bijective reparameterization of all symmetry-allowed directional $O(3)$ tensor-product paths, reducing angular-coupling complexity from the dense $\mathcal{O}(L^6)$ upper bound to $\mathcal{O}(L^3)$ while preserving exact $O(3)$ equivariance. Joint real- and reciprocal-space supervision targets Hamiltonian accuracy and wavefunction fidelity. With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements. In a centrosymmetric crystal, enforcing inversion equivariance suppresses spurious symmetry-forbidden second-order optical responses by four to five orders of magnitude despite comparable band-energy errors. The model captures Rashba splittings, intrinsic spin Hall conductivity, and Berry curvature without property-specific fine-tuning, demonstrating a unified approach to predicting electronic properties and quantum responses.

## Summary (pipeline, original wording)

- **Problem:** Machine-learned Hamiltonians can accelerate electronic-structure calculations, but accurate real-space Hamiltonian matrix elements alone do not guarantee reliable predictions of quantum responses.
- **Method:** We introduce NextHAM-V2, a physics-informed Transformer that embeds inversion parity into local-frame $SO(2)$ operators.
- **Key result:** We introduce NextHAM-V2, a physics-informed Transformer that embeds inversion parity into local-frame $SO(2)$ operators.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** $SO(2)$; $O(3)$; $\mathcal{O}(L^6)$
- **Source:** https://arxiv.org/abs/2612.33916v1
- **Key numbers:**
  - 46 reported value (%) — With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements. (source: https://arxiv.org/abs/2612.33916v1)
  - 1.417 reported value — With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements. (source: https://arxiv.org/abs/2612.33916v1)
  - 0.77 reported value — With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements. (source: https://arxiv.org/abs/2612.33916v1)
  - 000 reported value — With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements. (source: https://arxiv.org/abs/2612.33916v1)
  - 68 reported value — With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements. (source: https://arxiv.org/abs/2612.33916v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce NextHAM-V2, a physics-informed Transformer that embeds inversion parity into local-frame $SO(2)$ operators.; With angular orders up to $l=7$, NextHAM-V2 reduces real-space Hamiltonian error by 46% (1.417 to 0.770 meV) relative to NextHAM-V1 across 3,000 structures spanning 68 elements.; In a centrosymmetric crystal, enforcing inversion equivariance suppresses spurious symmetry-forbidden second-order optical responses by four to five orders of magnitude despite comparable band-energy errors.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
