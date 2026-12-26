# Magnetic structure prediction with E(3)-equivariant graph neural networks

- Paper: [2612.38605](https://arxiv.org/abs/2612.38605v1)
- Authors: Jiefeng Ye, Haotian Liu, Yongping Zheng, Zhigao Huang, Jian-Min Zhang
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #25 · Score: 0.3252
- Topics: ML Interatomic Potentials

## Abstract

Atomic-scale spin arrangements in crystals underpin diverse emergent quantum phenomena and spintronic functionalities. Predicting magnetic configurations remains challenging owing to the vast space of possible spin orientations, while experimental constraints leave most magnetic structures undetermined. Recent approaches to magnetic structure prediction typically combine symmetry-guided candidate enumeration with first-principles energy screening, a strategy that remains computationally demanding and has limited applicability to low-symmetry systems. Here we present an E(3)-equivariant graph neural network that directly predicts atom-resolved magnetic configurations from crystal structures alone. The network learns local geometric representations through self-supervised pretraining on a large dataset of crystal structures from the Materials Project and is subsequently fine-tuned on approximately 2,500 magnetic structures from MAGNDATA to predict atomic magnetic moments as axial vectors. High-throughput density functional theory (DFT) calculations demonstrate the energetic viability and fidelity of the predicted magnetic configurations. The resulting DFT-converged states further enable iterative model refinement, improving predictive accuracy. Finally, large-scale predictions reveal a rich landscape of spin arrangements and facilitate the exploration of emergent physical properties. Our work establishes a scalable and iterative framework for predicting complex magnetic structures and accelerating the discovery of functional magnetic materials.

## Summary (pipeline, original wording)

- **Problem:** Atomic-scale spin arrangements in crystals underpin diverse emergent quantum phenomena and spintronic functionalities.
- **Method:** Here we present an E(3)-equivariant graph neural network that directly predicts atom-resolved magnetic configurations from crystal structures alone.
- **Key result:** Here we present an E(3)-equivariant graph neural network that directly predicts atom-resolved magnetic configurations from crystal structures alone.
- **Claimed novelty:** Recent approaches to magnetic structure prediction typically combine symmetry-guided candidate enumeration with first-principles energy screening, a strategy that remains computationally demanding and has limited applicability to low-symmetry systems.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Predicting magnetic configurations remains challenging owing to the vast space of possible spin orientations, while experimental constraints leave most magnetic structures undetermined.; Recent approaches to magnetic structure prediction typically combine symmetry-guided candidate enumeration with first-principles energy screening, a strategy that remains computationally demanding and has limited applicability to low-symmetry systems.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.38605v1
- **Key numbers:**
  - 500 reported value — The network learns local geometric representations through self-supervised pretraining on a large dataset of crystal structures from the Materials Project and is subsequently fine-tuned on approximate (source: https://arxiv.org/abs/2612.38605v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: prediction
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Recent approaches to magnetic structure prediction typically combine symmetry-guided candidate enumeration with first-principles energy screening, a strategy that remains computationally demanding and has limited applica; Here we present an E(3)-equivariant graph neural network that directly predicts atom-resolved magnetic configurations from crystal structures alone.; Finally, large-scale predictions reveal a rich landscape of spin arrangements and facilitate the exploration of emergent physical properties.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
