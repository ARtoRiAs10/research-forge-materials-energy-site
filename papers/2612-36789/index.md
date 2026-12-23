# Retrospective Deep-Learning Analysis of Ammonia Kinetic Models Reveals a Convergent Kinetic Backbone

- Paper: [2612.36789](https://arxiv.org/abs/2612.36789v1)
- Authors: Yuntian Zhou, Pengxiao Lin, Zhiwei Wang, Zhi-Qin John Xu, Tianhan Zhang, Zheng Chen
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Recent NH$_3$ and NH$_3$/H$_2$ detailed kinetic mechanisms have expanded rapidly, yet significant discrepancies in pathway structure and rate parameters continue to hinder robust prediction and practical deployment. We apply a unified two-stage deep-learning workflow - mechanism reduction (DeePMR) followed by parameter optimization (DeePMO) - to seven widely used NH$_3$ and NH$_3$/H$_2$ models. Using NUIG_2024 as a representative parent, we obtain an 18-species optimized skeletal model, NUIG$_{opt}$, that maintains mean relative errors below 25% for ignition delay time and below 15% for laminar flame speed over broad conditions (T = 1000-2500 K, P = 0.5-20 atm, $φ$ = 0.5-2.0), while providing 1.28$\times$ and 3.05$\times$ speedups, respectively. Extending the pipeline to all seven mechanisms shows that optimization consistently suppresses reduction-induced errors without sacrificing the computational speedups achieved during reduction. Species-reaction network analysis and similarity metrics reveal a target-conditioned convergent N-H-O backbone shared across the simplified ammonia mechanisms, increasing pathway overlap from 29% in the detailed models to 67% in the skeletal ones. The same framework also identifies a conserved C$_1$-C$_2$ backbone in foundational CH$_4$ mechanisms and recurrent C-N cross-talk pathways in CH$_4$/NH$_3$ blends. Finally, the DeePMO-trained surrogate provides an objective-consistent sensitivity diagnostic obtained directly from the optimization-trained response surface; its reaction rankings agree with conventional perturbation analysis and help interpret which rate parameters govern the optimization landscape under the same targets and conditions used for optimization.

## Summary (pipeline, original wording)

_No summary generated._
