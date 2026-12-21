# ReFract: Projection-aware diffusion model with Radon-domain attention for noise-robust electron backscatter diffraction pattern restoration and crystallographic indexing

- Paper: [2612.30273](https://arxiv.org/abs/2612.30273v1)
- Authors: Hoang Hai Nam Nguyen, Chihun Lee, Jaimyun Jung, Eun Young Kim, Kyung Song, Sang-Won Lee, Seong-Hoon Kang, Ho Won Lee
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #23 · Score: 0.2776
- Topics: Composites

## Abstract

Electron backscatter diffraction (EBSD) is a widely used technique for measuring the crystal orientation and microstructure of crystalline materials, recording a diffraction image, the Kikuchi pattern, at every scan point. Under insufficient beam current, short exposure time, or elevated camera gain, noise obscures the Kikuchi bands and degrades indexing, the step that assigns an orientation from band geometry. Restoration must therefore preserve band geometry, not pixel fidelity alone, because indexers read that geometry in the Hough or Radon domain, where each line-like band becomes a single localized peak. This study proposes Radon-enhanced feature refinement with attention in cross-domain transform (ReFract), a conditional diffusion framework that couples image-space denoising with Radon-domain structural priors through an attention module. Pure nickel and Ti-6Al-4V alloy EBSD datasets were evaluated under both in-distribution and out-of-distribution acquisition conditions against convolutional, transformer, and diffusion baselines. ReFract achieves competitive peak signal-to-noise ratio (PSNR) and structural similarity (SSIM), and the most favorable downstream indexing metrics for both materials. On the out-of-distribution Ti-6Al-4V scan, it raises the indexing success rate from 73.4% for the defective input to 96.1% and reduces the mean misorientation from 33.6 to 1.10 degrees. The best baseline reaches 94.9% and 1.76 degrees. Qualitatively, it yields cleaner Kikuchi bands and better-preserved band intersections, and the resulting inverse pole figure orientation maps are more spatially coherent. These results indicate that projection-guided diffusion improves EBSD restoration when downstream crystallographic fidelity matters as much as visual quality.

## Summary (pipeline, original wording)

- **Problem:** Electron backscatter diffraction (EBSD) is a widely used technique for measuring the crystal orientation and microstructure of crystalline materials, recording a diffraction image, the Kikuchi pattern, at every scan point.
- **Method:** Under insufficient beam current, short exposure time, or elevated camera gain, noise obscures the Kikuchi bands and degrades indexing, the step that assigns an orientation from band geometry.
- **Key result:** Pure nickel and Ti-6Al-4V alloy EBSD datasets were evaluated under both in-distribution and out-of-distribution acquisition conditions against convolutional, transformer, and diffusion baselines.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30273v1
- **Key numbers:**
  - 73.4 reported value (%) — On the out-of-distribution Ti-6Al-4V scan, it raises the indexing success rate from 73.4% for the defective input to 96.1% and reduces the mean misorientation from 33.6 to 1.10 degrees. (source: https://arxiv.org/abs/2612.30273v1)
  - 96.1 reported value (%) — On the out-of-distribution Ti-6Al-4V scan, it raises the indexing success rate from 73.4% for the defective input to 96.1% and reduces the mean misorientation from 33.6 to 1.10 degrees. (source: https://arxiv.org/abs/2612.30273v1)
  - 33.6 reported value — On the out-of-distribution Ti-6Al-4V scan, it raises the indexing success rate from 73.4% for the defective input to 96.1% and reduces the mean misorientation from 33.6 to 1.10 degrees. (source: https://arxiv.org/abs/2612.30273v1)
  - 1.1 reported value — On the out-of-distribution Ti-6Al-4V scan, it raises the indexing success rate from 73.4% for the defective input to 96.1% and reduces the mean misorientation from 33.6 to 1.10 degrees. (source: https://arxiv.org/abs/2612.30273v1)
  - 94.9 reported value (%) — The best baseline reaches 94.9% and 1.76 degrees. (source: https://arxiv.org/abs/2612.30273v1)
  - 1.76 reported value — The best baseline reaches 94.9% and 1.76 degrees. (source: https://arxiv.org/abs/2612.30273v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 2/5 — baseline: potential for adaptation is plausible but unverified
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Under insufficient beam current, short exposure time, or elevated camera gain, noise obscures the Kikuchi bands and degrades indexing, the step that assigns an orientation from band geometry.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
