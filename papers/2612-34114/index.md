# Rank-optimal, spectrally controlled implicit neural representations of EBSD enable indexing-free subgrain analysis

- Paper: [2612.34114](https://arxiv.org/abs/2612.34114v1)
- Authors: I-Tzu Huang, Marat I. Latypov
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Tensor-factorized implicit neural representations (TF-INR) of electron backscatter diffraction (EBSD) scans were recently introduced to provide continuous, differentiable descriptions of diffraction patterns, enabling microstructural analysis beyond the discrete measurement grid. The original representations relied on manual selection of the factorization rank, were prone to spurious high-frequency fluctuations in their diffraction-gradient fields, and allowed only qualitative analysis of these fields. Here, we introduce a procedure based on principal component analysis (PCA) that determines the optimal rank before neural training and incorporate spectral control to suppress spurious fluctuations in the learned diffraction-gradient field. We further demonstrate how hierarchical watershed segmentation of the gradient field yields quantitative microstructural information. Applied to an interstitial-free steel, the framework resolves individual subgrain regions and enables their size to be measured directly from the diffraction-gradient field. The continuous representation also preserves grain boundary positions under severe undersampling: with only $1\%$ of the original measurement positions, TF-INR achieves a mean offset of $1.88$ pixels relative to the reference grain boundary positions, compared with $3.61$ and $3.05$ pixels for bilinear and bicubic PCA interpolation, respectively. This work thereby establishes a direct, indexing-free, and automated route from EBSD measurements to quantitative analysis of grain and subgrain structures.

## Summary (pipeline, original wording)

_No summary generated._
