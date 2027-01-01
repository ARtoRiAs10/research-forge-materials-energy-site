# QPty: A high-performance software package for efficient and robust electron ptychography

- Paper: [2612.50740](https://arxiv.org/abs/2612.50740v1)
- Authors: Xingke Fu, Pengcheng Li, Hongbo Han, Huaicheng Yuan, Zhen Chen
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Multislice electron ptychography enables atomic-resolution phase-contrast imaging and three-dimensional structural characterization beyond the resolution limits of conventional imaging methods. However, its widespread adoption remains limited by high computational costs, substantial memory requirements, and sensitivity to experimental uncertainties. Here, we introduce QPty, a new CUDA C/C++ software package that implements the least-squares maximum-likelihood ptychographic algorithm, supports mixed-state probes and multislice objects, and incorporates dedicated modules to account for experimental uncertainties. QPty is optimized for computationally demanding multislice reconstructions, with improvements in computational efficiency, convergence, robustness, and accuracy. Benchmarked on consumer-grade GPUs using 4D-STEM datasets, QPty achieves iteration rates 1.6-4.8 times those of PtyRAD and 7.5-44.8 times those of fold_slice, while reducing GPU memory consumption by factors of 1.4-5.9 and 1.5-5.2, respectively. Reconstructions of experimental 4D-STEM data from PrScO$_3$ demonstrate isotropic lateral information transfer down to 20 pm, a depth resolution of 2.0 nm, a precision of 0.4 pm in Pr atomic positions, and a relative precision better than 3% in phase magnitude. To mitigate scan instabilities, QPty incorporates optimized object-gradient and intensity-gradient methods for probe-position correction, with the latter exhibiting greater robustness against severe scan distortions. By combining computational efficiency with quantitative accuracy, QPty enables near-real-time feedback over practical fields of view, resolving point-defect features in approximately 5 s on a single consumer-grade GPU. These capabilities make quantitative multislice electron ptychography more accessible for routine structural characterization in both fundamental research and industrial applications.

## Summary (pipeline, original wording)

_No summary generated._
