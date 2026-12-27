# Ab initio learning of electronic ground states and responses

- Paper: [2612.34181](https://arxiv.org/abs/2612.34181v1)
- Authors: Tianyu Zhang, Roy Liu, Tong Su, Yongqiang Cheng, Zhantao Chen
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #44 · Score: 0.3061
- Topics: ML Interatomic Potentials

## Abstract

Electronic structure underlies many materials properties and provides a fundamental basis for understanding and discovering materials. Ab initio methods such as density functional theory (DFT) and density functional perturbation theory (DFPT) provide predictive access to electronic ground states and their responses, but their computational cost limits the exploration of vast configurational and compositional spaces, a challenge further amplified by generative models. Here, we introduce Implicit Neural Electronic Structure (INES), a framework for the ab initio learning of electronic ground states and first-order responses directly from the governing variational and perturbative equations, without requiring DFT- or DFPT-generated electronic-state labels. We show that INES captures ground-state and response physics across crystal structures and chemical compositions, generalizes to substantially larger systems, and enables systematic refinement toward first-principles accuracy. Across diverse materials, refinement yields a median relative polarizability error of approximately 0.2% with respect to DFPT. These capabilities establish a route toward scalable and transferable electronic-state models that combine rapid materials evaluation with controllable first-principles accuracy.

## Summary (pipeline, original wording)

- **Problem:** Ab initio methods such as density functional theory (DFT) and density functional perturbation theory (DFPT) provide predictive access to electronic ground states and their responses, but their computational cost limits the exploration of vast configurational and compositional spaces, a challenge further amplified by generative models.
- **Method:** Here, we introduce Implicit Neural Electronic Structure (INES), a framework for the ab initio learning of electronic ground states and first-order responses directly from the governing variational and perturbative equations, without requiring DFT- or DFPT-generated electronic-state labels.
- **Key result:** Across diverse materials, refinement yields a median relative polarizability error of approximately 0.2% with respect to DFPT.
- **Claimed novelty:** Here, we introduce Implicit Neural Electronic Structure (INES), a framework for the ab initio learning of electronic ground states and first-order responses directly from the governing variational and perturbative equations, without requiring DFT- or DFPT-generated electronic-state labels.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.34181v1
- **Key numbers:**
  - 0.2 reported value (%) — Across diverse materials, refinement yields a median relative polarizability error of approximately 0.2% with respect to DFPT. (source: https://arxiv.org/abs/2612.34181v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Ab initio methods such as density functional theory (DFT) and density functional perturbation theory (DFPT) provide predictive access to electronic ground states and their responses, but their computational cost limits t; Here, we introduce Implicit Neural Electronic Structure (INES), a framework for the ab initio learning of electronic ground states and first-order responses directly from the governing variational and perturbative equati; We show that INES captures ground-state and response physics across crystal structures and chemical compositions, generalizes to substantially larger systems, and enables systematic refinement toward first-principles acc; These capabilities establish a route toward scalable and transferable electronic-state models that combine rapid materials evaluation with controllable first-principles accuracy.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
