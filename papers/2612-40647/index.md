# Magnetic Structures Database for Two-Dimensional Materials: Symmetry-Aided Magnetic Structure Generation and High-Throughput Calculations

- Paper: [2612.40647](https://arxiv.org/abs/2612.40647v1)
- Authors: Dingwen Zhang, Hanjing Zhou, Yuxuan Mu, Erjun Kan, Chun-Gang Duan, Di Wang, Huimei Liu, Xin-Gao Gong, Xiangang Wan
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.3555
- Topics: Batteries

## Abstract

Two-dimensional (2D) magnets offer a platform for exploring emergent quantum phenomena and developing atomically thin devices. Many of these phenomena and functionalities depend on microscopic magnetic structures and the resulting magnetic symmetries, yet such structures have been experimentally established for only a few dozen 2D materials, hindering the systematic discovery of functional magnets. To address this limitation, we construct a magnetic structures database for 2D materials using our recently developed candidate generation method based on Landau phase-transition theory and irreducible representation analysis. The method uses maximal magnetic subgroups and the high-symmetry-direction approximation, achieving 90% coverage of experimental magnetic structures in a three-dimensional benchmark of four high-symmetry crystal systems. We apply this method to 19,815 crystal structures selected from five major 2D materials databases (C2DB, MC2D, 2DMatPedia, JARVIS, and BiDB), generating $\sim 30$ candidate magnetic structures per material on average. Through high-throughput first-principles calculations at three Hubbard $U$ values ($U=0$, $U_{\mathrm{lr}}/2$ and $U_{\mathrm{lr}}$), with $U_{\mathrm{lr}}$ determined for each material using the linear-response approach, we identify 5,855 magnetic materials and construct the Magnetic Structures Database for Two-Dimensional Materials (MSD2D). The database enables systematic searches for functional materials. We identify 526 magnetic topological materials, including 175 Chern insulator candidates, 16 of which have band gaps $>20$ meV. We also identify 507 unconventional magnets, including 171 altermagnets and 296 odd-parity magnets. These results establish MSD2D as a platform for investigating 2D magnetism and discovering functional magnetic materials.

## Summary (pipeline, original wording)

- **Problem:** Two-dimensional (2D) magnets offer a platform for exploring emergent quantum phenomena and developing atomically thin devices.
- **Method:** Many of these phenomena and functionalities depend on microscopic magnetic structures and the resulting magnetic symmetries, yet such structures have been experimentally established for only a few dozen 2D materials, hindering the systematic discovery of functional magnets.
- **Key result:** Two-dimensional (2D) magnets offer a platform for exploring emergent quantum phenomena and developing atomically thin devices.
- **Claimed novelty:** Through high-throughput first-principles calculations at three Hubbard $U$ values ($U=0$, $U_{\mathrm{lr}}/2$ and $U_{\mathrm{lr}}$), with $U_{\mathrm{lr}}$ determined for each material using the linear-response approach, we identify 5,855 magnetic materials and construct the Magnetic Structures Database for Two-Dimensional Materials (MSD2D).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** To address this limitation, we construct a magnetic structures database for 2D materials using our recently developed candidate generation method based on Landau phase-transition theory and irreducible representation analysis.
- **Datasets:** MATH
- **Equations (LaTeX):** $\sim 30$; $values ($; $,$
- **Source:** https://arxiv.org/abs/2612.40647v1
- **Key numbers:**
  - 90 reported value (%) — The method uses maximal magnetic subgroups and the high-symmetry-direction approximation, achieving 90% coverage of experimental magnetic structures in a three-dimensional benchmark of four high-symme (source: https://arxiv.org/abs/2612.40647v1)
  - 19 reported value — We apply this method to 19,815 crystal structures selected from five major 2D materials databases (C2DB, MC2D, 2DMatPedia, JARVIS, and BiDB), generating $\sim 30$ candidate magnetic structures per mat (source: https://arxiv.org/abs/2612.40647v1)
  - 815 reported value — We apply this method to 19,815 crystal structures selected from five major 2D materials databases (C2DB, MC2D, 2DMatPedia, JARVIS, and BiDB), generating $\sim 30$ candidate magnetic structures per mat (source: https://arxiv.org/abs/2612.40647v1)
  - 30 reported value — We apply this method to 19,815 crystal structures selected from five major 2D materials databases (C2DB, MC2D, 2DMatPedia, JARVIS, and BiDB), generating $\sim 30$ candidate magnetic structures per mat (source: https://arxiv.org/abs/2612.40647v1)
  - 855 reported value — Through high-throughput first-principles calculations at three Hubbard $U$ values ($U=0$, $U_{\mathrm{lr}}/2$ and $U_{\mathrm{lr}}$), with $U_{\mathrm{lr}}$ determined for each material using the line (source: https://arxiv.org/abs/2612.40647v1)
  - 526 reported value — We identify 526 magnetic topological materials, including 175 Chern insulator candidates, 16 of which have band gaps $>20$ meV. (source: https://arxiv.org/abs/2612.40647v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To address this limitation, we construct a magnetic structures database for 2D materials using our recently developed candidate generation method based on Landau phase-transition theory and irreducible representation ana; We apply this method to 19,815 crystal structures selected from five major 2D materials databases (C2DB, MC2D, 2DMatPedia, JARVIS, and BiDB), generating $\sim 30$ candidate magnetic structures per material on average.; Through high-throughput first-principles calculations at three Hubbard $U$ values ($U=0$, $U_{\mathrm{lr}}/2$ and $U_{\mathrm{lr}}$), with $U_{\mathrm{lr}}$ determined for each material using the linear-response approach; We identify 526 magnetic topological materials, including 175 Chern insulator candidates, 16 of which have band gaps $>20$ meV.; We also identify 507 unconventional magnets, including 171 altermagnets and 296 odd-parity magnets.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
