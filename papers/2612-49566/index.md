# Calphad model optimization, uncertainty quantification, and experimental design from analytical Jansson derivatives

- Paper: [2612.49566](https://arxiv.org/abs/2612.49566v1)
- Authors: Brandon Bocklund
- Published: 2026-12-31 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Uncertainty quantification (UQ) and propagation (UP) of Calphad model parameters have been of interest to both model developers and practitioners, but existing tools have quantified and propagated uncertainty by expensive sampling approaches or through surrogate models that lose the physical constraints and generality of a Gibbs energy minimizer. In this work, the parameter residual Jacobian is computed from analytical Jansson derivatives of equilibria found by global minimization, with one factorization of the equilibrium matrix per equilibrium for all the parameters. Computing the Jacobian requires the same work as computing the gradient of the likelihood, and the single factorization makes each evaluation faster than with a recently proposed gradient-based method that factorizes the equilibrium matrix once for each parameter. Nonlinear least squares with the Jacobian fits the parameters in orders of magnitude fewer evaluations than derivative-free optimizers. The Laplace approximation is used on the parameter residual Jacobian to give an analytical Gaussian estimate of the posterior distribution without the use of any sampling or surrogate models. For Cu-Mg-Ni, the Laplace approximation and the uncertainty propagated from it agree with those from ensemble Markov Chain Monte Carlo sampling in the mode of the fit, and the sampling required five orders of magnitude more evaluations of the likelihood. The same Jacobian also gives the sensitivities of the data to the parameters, the propagated uncertainty of phase diagrams and properties, and the expected information gain of new experiments. Examples of model parameter optimization, sensitivity analysis, UQ, UP, and the use of uncertainty information in the design of experiments are given for the Cu-Mg-Ni ternary system. This approach is implemented in the open-source PyCalphad and ESPEI software packages.

## Summary (pipeline, original wording)

_No summary generated._
