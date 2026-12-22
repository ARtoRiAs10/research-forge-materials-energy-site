# Local natural orbital coupled-cluster theory with gradients I: Analytical formalism and implementation

- Paper: [2612.29382](https://arxiv.org/abs/2612.29382v1)
- Authors: Yu Jin, Bokang Hou, Zhenling Wang, Jiace Sun, Xing Zhang, Sandeep Sharma, Garnet Kin-Lic Chan, Huanchen Zhai, Timothy C. Berkelbach
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #30 · Score: 0.3057
- Topics: ML Interatomic Potentials

## Abstract

We derive and implement analytical nuclear gradients for local natural orbital coupled-cluster theory with single, double, and perturbative triple excitations [LNO-CCSD(T)] based on a closed-shell Hartree-Fock reference. Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes. Combined with density fitting and a memory-efficient treatment of the molecular MP2 amplitudes and their response, the present implementation enables energy and gradient calculations for systems containing 2,000 atomic orbitals in a few hours and 4,000-5,000 atomic orbitals in 1-2 days, all on a single computational node. We examine the accuracy and smoothness of LNO-CCSD(T) potential energy surfaces and demonstrate that an MP2 correction for LNO truncation improves the accuracy of both energies and analytical nuclear gradients. Applications to the water octamer yield sub-milliangstrom agreement with the canonical CCSD(T) equilibrium geometry at tight truncation thresholds and root-mean-square errors in harmonic vibrational frequencies below 4 cm$^{-1}$ for all thresholds considered. We further demonstrate the feasibility of transition-state optimization for a molecular complex containing 63 atoms and 2,203 atomic orbitals. These developments enable high-accuracy investigations of molecular structures, chemical reactions, and vibrational properties beyond the practical reach of canonical CCSD(T), as well as the nuclear forces needed for the efficient training of machine-learning interatomic potentials.

## Summary (pipeline, original wording)

- **Problem:** We derive and implement analytical nuclear gradients for local natural orbital coupled-cluster theory with single, double, and perturbative triple excitations [LNO-CCSD(T)] based on a closed-shell Hartree-Fock reference.
- **Method:** Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes.
- **Key result:** Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orbital spaces, and fragment coupled-cluster amplitudes.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $^{-1}$
- **Source:** https://arxiv.org/abs/2612.29382v1
- **Key numbers:**
  - 000 reported value — Combined with density fitting and a memory-efficient treatment of the molecular MP2 amplitudes and their response, the present implementation enables energy and gradient calculations for systems conta (source: https://arxiv.org/abs/2612.29382v1)
  - 000 reported value — Combined with density fitting and a memory-efficient treatment of the molecular MP2 amplitudes and their response, the present implementation enables energy and gradient calculations for systems conta (source: https://arxiv.org/abs/2612.29382v1)
  - 000 reported value — Combined with density fitting and a memory-efficient treatment of the molecular MP2 amplitudes and their response, the present implementation enables energy and gradient calculations for systems conta (source: https://arxiv.org/abs/2612.29382v1)
  - 63 reported value — We further demonstrate the feasibility of transition-state optimization for a molecular complex containing 63 atoms and 2,203 atomic orbitals. (source: https://arxiv.org/abs/2612.29382v1)
  - 203 reported value — We further demonstrate the feasibility of transition-state optimization for a molecular complex containing 63 atoms and 2,203 atomic orbitals. (source: https://arxiv.org/abs/2612.29382v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, optimization, application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We derive and implement analytical nuclear gradients for local natural orbital coupled-cluster theory with single, double, and perturbative triple excitations [LNO-CCSD(T)] based on a closed-shell Hartree-Fock reference.; Starting from the coupled-perturbed equations, we develop an explicit $Z$-vector formulation accounting for the response of molecular orbitals, localized occupied orbitals, molecular MP2 amplitudes, retained fragment orb; We examine the accuracy and smoothness of LNO-CCSD(T) potential energy surfaces and demonstrate that an MP2 correction for LNO truncation improves the accuracy of both energies and analytical nuclear gradients.; We further demonstrate the feasibility of transition-state optimization for a molecular complex containing 63 atoms and 2,203 atomic orbitals.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
