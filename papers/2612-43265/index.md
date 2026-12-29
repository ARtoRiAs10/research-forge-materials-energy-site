# Low-Cost Perturbative Energy Correction for Incompletely Converged Configuration Interaction Wave Functions

- Paper: [2612.43265](https://arxiv.org/abs/2612.43265v1)
- Authors: Mingyu Qiu, Yuejia Zhang, Zhenlin Zhang, Zhiyuan Zhang, Yingzhou Li, Wei Hu
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Accurate configuration interaction (CI) energies can be obtained before the CI coefficients are fully converged. We develop an energy post-processing method based on the projected diagonal Olsen correction to recover the energy missed by incomplete coefficient convergence within a selected determinant space. Given the current CI vector, its residual, and the Hamiltonian diagonal, the scalar correction is evaluated in one pass without an additional Hamiltonian application. For nearly diagonal Hamiltonians and an input wave-function error of $O(\varepsilon)$, the correction cancels the leading second-order energy error and gives an $O(\varepsilon^3)$ estimate. Third-order accuracy is optimal given these inputs. The same correction yields a trial state whose Rayleigh quotient is variational and has $O(\varepsilon^4)$ error in this regime. Evaluating that quotient requires one additional Hamiltonian application. A local spectral analysis explains why the scalar estimate can overcorrect the energy for a fixed Hamiltonian. In adaptive sampling CI, the scalar correction reaches selected energy tolerances one to three Davidson iterations earlier. In projector CI for H$_2$O, one corrected trial state recovers $93.4\%$ of the energy lowering obtained by post-diagonalization at less than one-fifth of the cost. For the Cr$_2$/Ahlrichs benchmark, adding the internal correction to iterative perturbative coordinate descent FCI reduces the time to reach the same energy target from $3.10$ to $1.87$ h.

## Summary (pipeline, original wording)

_No summary generated._
