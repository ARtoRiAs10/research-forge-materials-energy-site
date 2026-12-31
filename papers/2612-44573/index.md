# I2DM: A Monte Carlo framework for ion irradiation on two-dimensional materials

- Paper: [2612.44573](https://arxiv.org/abs/2612.44573v1)
- Authors: Tianzhao Li, Wenjin Gao, Guoxiang Zhi, Shuwei Zhai, Jiahua Xu, Ling Zhang, Weijuan Hu, Biyu Song, Shuoke Xu, Miao Zhou
- Published: 2026-12-28 · Venue: Computer Physics Communications 308, 109445 (2025)
- Citations: 7 (0 influential)
- Rank: #23 · Score: 0.3319
- Topics: ML Interatomic Potentials

## Abstract

Recent years have witnessed a surge of research on the structure, property and performance engineering of two-dimensional (2D) materials by ion irradiation. Compared to the 3D counterparts, 2D systems exhibit drastically different and even counter-intuitive irradiation response, and an atomic insight into the ion bombardment and defect formation is essential. In this work, we develop a theoretical framework I2DM for simulating ion irradiation on two-dimensional (2D) materials using Monte Carlo (MC) algorithm. I2DM can generate incident ions with adjustable ion species, incident energy, ion fluence and incident angle. Based on binary collision approximation (BCA), the primary collisions, cascade collisions and defect recombination during irradiation process are explicitly described. As output, details on the defect type/yield and morphology of irradiated material are provided. We have performed systematic simulations on three typical 2D structures, including graphene, h-BN, and MoS2 under different ion irradiation conditions, and reveal that the obtained results are in excellent agreement with the available experimental measurements and molecular dynamics data. The developed framework is generally applicable and computationally efficient, highly valuable for understanding the fundamental mechanism of ion irradiation on 2D systems and designing/optimizing low-dimensional structures for nanoelectronics, spintronics, optics, energy storage and environmental protection.

## Summary (pipeline, original wording)

- **Problem:** Recent years have witnessed a surge of research on the structure, property and performance engineering of two-dimensional (2D) materials by ion irradiation.
- **Method:** In this work, we develop a theoretical framework I2DM for simulating ion irradiation on two-dimensional (2D) materials using Monte Carlo (MC) algorithm.
- **Key result:** Recent years have witnessed a surge of research on the structure, property and performance engineering of two-dimensional (2D) materials by ion irradiation.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.44573v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Recent years have witnessed a surge of research on the structure, property and performance engineering of two-dimensional (2D) materials by ion irradiation.; In this work, we develop a theoretical framework I2DM for simulating ion irradiation on two-dimensional (2D) materials using Monte Carlo (MC) algorithm.; We have performed systematic simulations on three typical 2D structures, including graphene, h-BN, and MoS2 under different ion irradiation conditions, and reveal that the obtained results are in excellent agreement with
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
