# PhononAgent: Efficient and Autonomous Phonon Calculations via Fine-Tuning of Machine-Learned Force Fields

- Paper: [2612.30066](https://arxiv.org/abs/2612.30066v1)
- Authors: Shuang Hu, Ruoyu Wang, Yuxiang Gao, Hongyu Wu, Fengyu Xie, Zhicheng Zhong
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #12 · Score: 0.3027
- Topics: ML Interatomic Potentials, Thermal Materials, Solar/PV

## Abstract

Computational studies of phonon-related properties face two major challenges: the high computational cost of accounting for anharmonicity even in simple bulk crystals, and the expertise required to obtain physically relevant configurations and reference labels in structurally complex systems. Here, we introduce PhononAgent, a framework that combines few-shot fine-tuning of machine-learned force fields (MLFFs) with a large language model (LLM)-based agent. PhononAgent employs fine-tuned MLFFs for force constant evaluation while autonomously orchestrating and adapting phonon calculation workflows without substantial expert intervention. We first benchmark PhononAgent on bulk AgI for anharmonic properties, including lattice thermal conductivity, anharmonic phonon dispersions, and mode Grueneisen parameters. Few-shot fine-tuning reduces phonon-frequency errors to the order of $10^{-2}$ THz and thermal-conductivity errors to around 1%, while achieving an approximately $10^{2}$-fold speedup over conventional density functional theory (DFT)-based workflows. The agent further diagnoses increased prediction errors under compression and adaptively revises its sampling strategy. To assess operational autonomy in structurally complex systems, we further investigate a silicon supercell containing vacancies and reconstructions and a MoSe$_2$/WS$_2$ heterobilayer. PhononAgent accurately reproduces the phonon spectra in both systems and autonomously addresses system-specific computational challenges, including construction of a dynamically stable Si supercell and resolution of unphysical interlayer separation during molecular dynamics (MD) sampling of MoSe$_2$/WS$_2$. These results demonstrate that combining few-shot MLFF fine-tuning with an LLM-based agent can alleviate both computational and operational barriers to phonon calculations.

## Summary (pipeline, original wording)

- **Problem:** Computational studies of phonon-related properties face two major challenges: the high computational cost of accounting for anharmonicity even in simple bulk crystals, and the expertise required to obtain physically relevant configurations and reference labels in structurally complex systems.
- **Method:** Here, we introduce PhononAgent, a framework that combines few-shot fine-tuning of machine-learned force fields (MLFFs) with a large language model (LLM)-based agent.
- **Key result:** Few-shot fine-tuning reduces phonon-frequency errors to the order of $10^{-2}$ THz and thermal-conductivity errors to around 1%, while achieving an approximately $10^{2}$-fold speedup over conventional density functional theory (DFT)-based workflows.
- **Claimed novelty:** We first benchmark PhononAgent on bulk AgI for anharmonic properties, including lattice thermal conductivity, anharmonic phonon dispersions, and mode Grueneisen parameters.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $10^{-2}$; $10^{2}$; $_2$
- **Source:** https://arxiv.org/abs/2612.30066v1
- **Key numbers:**
  - 10 reported value — Few-shot fine-tuning reduces phonon-frequency errors to the order of $10^{-2}$ THz and thermal-conductivity errors to around 1%, while achieving an approximately $10^{2}$-fold speedup over conventiona (source: https://arxiv.org/abs/2612.30066v1)
  - 1 reported value (%) — Few-shot fine-tuning reduces phonon-frequency errors to the order of $10^{-2}$ THz and thermal-conductivity errors to around 1%, while achieving an approximately $10^{2}$-fold speedup over conventiona (source: https://arxiv.org/abs/2612.30066v1)
  - 10 reported value — Few-shot fine-tuning reduces phonon-frequency errors to the order of $10^{-2}$ THz and thermal-conductivity errors to around 1%, while achieving an approximately $10^{2}$-fold speedup over conventiona (source: https://arxiv.org/abs/2612.30066v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, benchmark, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we introduce PhononAgent, a framework that combines few-shot fine-tuning of machine-learned force fields (MLFFs) with a large language model (LLM)-based agent.; We first benchmark PhononAgent on bulk AgI for anharmonic properties, including lattice thermal conductivity, anharmonic phonon dispersions, and mode Grueneisen parameters.; To assess operational autonomy in structurally complex systems, we further investigate a silicon supercell containing vacancies and reconstructions and a MoSe$_2$/WS$_2$ heterobilayer.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
