# A machine-learned potential for charged defects in chalcogenide semiconductors

- Paper: [2612.29862](https://arxiv.org/abs/2612.29862v1)
- Authors: Md Habibur Rahman, Yi Yang, Brian DeCost, Arun Mannodi-Kanakkithodi
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.2990
- Topics: Solar/PV, ML Interatomic Potentials, Thermal Materials

## Abstract

Charged point defects control doping and carrier recombination in chalcogenide solar absorbers, but density functional theory (DFT) calculations of their many charge states and configurations are expensive. Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-II-IV-VI$_4$ chalcogenide semiconductors, and a total of 15,853 defect charge states. One set of weights takes the total charge through a charge embedding and a charge-equilibration head, and the level of theory through six output heads. Starting from rattled structures, DefectNet relaxations reproduce the defect formation energies and charge transition levels of the PBEsol generalized gradient approximation (GGA) with root-mean-square errors of 0.34 eV and 0.22 eV and vacancy migration energy barriers with an error of 0.08 eV. The same model yields configuration-coordinate diagrams and charge-resolved phonons of a Bi defect complex in CdSe$_{0.06}$Te$_{0.94}$ and screens 76 defect types involving 101,580 relaxations across CdSe$_x$Te$_{1-x}$ and Cd$_{1-y}$Zn$_y$Te alloys. DefectNet could be used to reduce the number of DFT calculations by screening all candidate defects first, followed by targeted DFT and targeted experiments on the dopants, alloy compositions, and annealing conditions that it selects.

## Summary (pipeline, original wording)

- **Problem:** Charged point defects control doping and carrier recombination in chalcogenide solar absorbers, but density functional theory (DFT) calculations of their many charge states and configurations are expensive.
- **Method:** Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-II-IV-VI$_4$ chalcogenide semiconductors, and a total of 15,853 defect charge states.
- **Key result:** Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-II-IV-VI$_4$ chalcogenide semiconductors, and a total of 15,853 defect charge states.
- **Claimed novelty:** DefectNet could be used to reduce the number of DFT calculations by screening all candidate defects first, followed by targeted DFT and targeted experiments on the dopants, alloy compositions, and annealing conditions that it selects.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $_2$; $_2$; $_4$
- **Source:** https://arxiv.org/abs/2612.29862v1
- **Key numbers:**
  - 184 reported value — Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-I (source: https://arxiv.org/abs/2612.29862v1)
  - 15 reported value — Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-I (source: https://arxiv.org/abs/2612.29862v1)
  - 853 reported value — Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-I (source: https://arxiv.org/abs/2612.29862v1)
  - 0.34 reported value — Starting from rattled structures, DefectNet relaxations reproduce the defect formation energies and charge transition levels of the PBEsol generalized gradient approximation (GGA) with root-mean-squar (source: https://arxiv.org/abs/2612.29862v1)
  - 0.22 reported value — Starting from rattled structures, DefectNet relaxations reproduce the defect formation energies and charge transition levels of the PBEsol generalized gradient approximation (GGA) with root-mean-squar (source: https://arxiv.org/abs/2612.29862v1)
  - 0.08 reported value — Starting from rattled structures, DefectNet relaxations reproduce the defect formation energies and charge transition levels of the PBEsol generalized gradient approximation (GGA) with root-mean-squar (source: https://arxiv.org/abs/2612.29862v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: control
- Compute: GPU-scale training/inference likely; prototype uses CPU-reduced toy setting.
- Algorithm steps: Here, we present DefectNet, a charge-aware machine-learned interatomic potential fine-tuned from the TECE foundation model on a DFT library of 7,184 bulk structures of II-VI, I-III-VI$_2$, and I$_2$-II-IV-VI$_4$ chalcoge; DefectNet could be used to reduce the number of DFT calculations by screening all candidate defects first, followed by targeted DFT and targeted experiments on the dopants, alloy compositions, and annealing conditions th
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
