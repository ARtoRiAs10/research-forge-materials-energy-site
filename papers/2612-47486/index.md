# AmorphousMat: A Large-Scale Amorphous Materials Database with Crystal-to-Glass Generative Modeling

- Paper: [2612.47486](https://arxiv.org/abs/2612.47486v1)
- Authors: Jaehyung Lee, Kent Zhang, Kamal Choudhary
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #5 · Score: 0.3937
- Topics: ML Interatomic Potentials

## Abstract

Amorphous materials are central to optical, electronic and energy technologies, yet computational materials databases remain almost entirely crystalline, because amorphous solids are hard to generate at scale. Here we introduce AmorphousMat, 202,741 amorphous structures made from JARVIS-DFT and Alexandria database with one melt-quench protocol and the ALIGNN-FF universal force field. Against 110 experimental results, DFT melt-quench densities have a mean absolute error (MAE) of 0.21 g/cm^3. ALIGNN-FF reproduces the DFT local structure and MAE, and is the most accurate of 21 universal force fields run through the same protocol. AmorphousMat enables generative modeling from composition alone: a graph-based diffusion model, ALIGNN-Inverse, generates a glass in about 50 s and reproduces held-out ALIGNN-FF melt-quench structures. Code and data are available at https://github.com/atomgptlab/amorphousmat and a web application at https://atomgpt.org/amorphous.

## Summary (pipeline, original wording)

- **Problem:** Amorphous materials are central to optical, electronic and energy technologies, yet computational materials databases remain almost entirely crystalline, because amorphous solids are hard to generate at scale.
- **Method:** Here we introduce AmorphousMat, 202,741 amorphous structures made from JARVIS-DFT and Alexandria database with one melt-quench protocol and the ALIGNN-FF universal force field.
- **Key result:** Here we introduce AmorphousMat, 202,741 amorphous structures made from JARVIS-DFT and Alexandria database with one melt-quench protocol and the ALIGNN-FF universal force field.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Amorphous materials are central to optical, electronic and energy technologies, yet computational materials databases remain almost entirely crystalline, because amorphous solids are hard to generate at scale.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47486v1
- **Key numbers:**
  - 202 reported value — Here we introduce AmorphousMat, 202,741 amorphous structures made from JARVIS-DFT and Alexandria database with one melt-quench protocol and the ALIGNN-FF universal force field. (source: https://arxiv.org/abs/2612.47486v1)
  - 741 reported value — Here we introduce AmorphousMat, 202,741 amorphous structures made from JARVIS-DFT and Alexandria database with one melt-quench protocol and the ALIGNN-FF universal force field. (source: https://arxiv.org/abs/2612.47486v1)
  - 110 reported value — Against 110 experimental results, DFT melt-quench densities have a mean absolute error (MAE) of 0.21 g/cm^3. (source: https://arxiv.org/abs/2612.47486v1)
  - 0.21 reported value — Against 110 experimental results, DFT melt-quench densities have a mean absolute error (MAE) of 0.21 g/cm^3. (source: https://arxiv.org/abs/2612.47486v1)
  - 21 reported value — ALIGNN-FF reproduces the DFT local structure and MAE, and is the most accurate of 21 universal force fields run through the same protocol. (source: https://arxiv.org/abs/2612.47486v1)
  - 50 reported value (s) — AmorphousMat enables generative modeling from composition alone: a graph-based diffusion model, ALIGNN-Inverse, generates a glass in about 50 s and reproduces held-out ALIGNN-FF melt-quench structures (source: https://arxiv.org/abs/2612.47486v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 1/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce AmorphousMat, 202,741 amorphous structures made from JARVIS-DFT and Alexandria database with one melt-quench protocol and the ALIGNN-FF universal force field.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
