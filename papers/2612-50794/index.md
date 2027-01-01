# Intrinsic irreducible Cartesian tensor carriers for efficient equivariant machine-learning interatomic potentials

- Paper: [2612.50794](https://arxiv.org/abs/2612.50794v1)
- Authors: Ruixiang Lin, Bojun Xiao, Guang-Jie Xia
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Equivariant machine-learning interatomic potentials (MLIPs) are usually more accurate and transferable but slower than invariant MLIPs. One key reason for their lower efficiency is that redundant entries in full Cartesian arrays of size $3^\ell$ increase runtime and GPU memory use, while spherical models retain costly Clebsch--Gordan tensor products. Here, we introduce intrinsic irreducible Cartesian tensor carriers (ICTC), which store rank-$\ell$ irreducible Cartesian tensors in $2\ell+1$ components instead of $3^\ell$, retaining all symmetry-allowed couplings, including pseudotensor couplings. The construction also extends to planar $O(2)$ and spin-coupled $SU(2)\times C_2$ carriers. An exact basis change converts MACE models to ICTC, preserving energies and forces. For efficient training and inference, we develop High Performance Extreme (HPX), which combines joint mixed adjoints with differentiable radial tables for training from scratch and fine-tuning. HPX can export fine-tuned models as native MACE checkpoints. On one $40$ GB A100 GPU, HPX achieves median speedups of $5.17\times$ for inference and $2.80\times$ for training over cuEquivariance-accelerated MACE, with over 90% lower median peak memory. In matched fine-tuning steps, HPX processes around $2\times$ as many configurations per second. On four $40$ GB A100 GPUs, HPX simulates lithium transport in $1.16$-million-atom Li$_7$P$_3$S$_{11}$ for $100$ ps and completes timesteps for $275$ million atoms using host-assisted paging.

## Summary (pipeline, original wording)

_No summary generated._
