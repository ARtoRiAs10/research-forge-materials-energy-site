# Fast multi-GPU time integration for finite-difference and finite-element micromagnetics: stray-field extrapolation and a matrix-free implicit solver in JAX

- Paper: [2612.39112](https://arxiv.org/abs/2612.39112v1)
- Authors: Dieter Suess, Robert Kraft, Florian Bruckner, Claas Abert
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We present two time-integration methods for GPU micromagnetics and their implementation in jaxmag, a JAX framework with a finite-difference (FD, FFT stray field) and a finite-element (FE, fast-multipole-method (FMM) stray field) backend behind one Python interface. First, for explicit integration the stray field is evaluated once per attempted Dormand-Prince 5(4) step and extrapolated linearly across the stages, reducing seven stray-field evaluations per step to one. With a fully fused lax.while_loop integrator the FD backend integrates the muMAG Standard Problem 4 at 1 nm resolution in 11.0 s of pure run time on a single GPU (NVIDIA B200), 2.5x faster than mumax3 on the same card at step counts within 3%. Second, for stiff problems an implicit integrator based on the numerical differentiation formulas (NDF) solves its Newton systems matrix-free by the generalized minimal residual method (GMRES), with the short-range Jacobian of the underlying operator splitting used as the Newton operator itself. No stray-field evaluation occurs inside the Krylov loop and no Newton matrix is ever assembled. On the FE backend this implicit integrator beats the explicit one already on Standard Problem 4 (37.8 vs 54.8 s, 2508 vs 35489 FMM calls), and on a stiff hard/soft bilayer (FD backend) it is up to 19x faster than mumax3. With block-Jacobi preconditioning it completes a 1.01 microsecond hysteresis sweep 32x faster (0.31 h vs 10.0 h, 268x fewer steps). The sharded FFT extends the FD backend to 216 million cells on eight GPUs (12.2 s per nanosecond, 27x faster than mumax3 on one GPU) and to Landau-Lifshitz-Gilbert (LLG) dynamics at $10^9$ cells.

## Summary (pipeline, original wording)

_No summary generated._
