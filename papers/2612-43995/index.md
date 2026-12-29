# Which observables reveal implementation errors in computational solid mechanics? Five reference problems and a fault-injection study

- Paper: [2612.43995](https://arxiv.org/abs/2612.43995v1)
- Authors: Shuvodeep De
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Code verification often rests on agreement of one final quantity with a reference. We ask which observables reveal implementation errors in history-dependent solid mechanics by applying competing checks to deliberately perturbed solvers. Five reference problems are released with an executable scorer: thermally driven annuli with an analytical contact history, a two-scale elastoplastic strip loaded along two paths to one displacement, a deposited wall with element activation and release, an elastoplastic cantilever design with its adjoint, and a manufactured elastic control. Nineteen seeded defects produced 29 defective submissions, of which 24 failed and five passed. Five of six defective annulus submissions reproduced the final exterior displacement exactly, because the response is reversible and ends with an open interface, yet all six failed the pressure and gap histories. Exchanging the isotropic and kinematic hardening moduli changed the strip reactions at the end of the first monotonic leg by less than $3\times10^{-5}$, but the end-of-path reactions by 11-26%. A full-history norm passed a wrong hardening rate that the end reactions exposed, and did so again in a test whose predictions were recorded beforehand. Three defective gradients still produced designs within 0.5% of the best-known objective, which a design-quality check correctly accepts and a derivative check rejects. In the wall, omitting annealing changed the computed released deflection by 14-18% on four meshes, which no qualified reference can yet judge, whereas a wrong birth configuration changed it by only 0.03% because annealing removed almost all of the error.

## Summary (pipeline, original wording)

_No summary generated._
