# Material and chamber transferability of an unsupervised neural azimuth estimation framework calibrated with a single labeled RHEED video

- Paper: [2612.36811](https://arxiv.org/abs/2612.36811v1)
- Authors: Bartłomiej Turowski, Zofia Kopacz-Maj, Wojciech Zaleszczyk, Piotr Wojnar, Tomasz Wojtowicz, Marcin M. Wysokiński
- Published: 2026-12-22 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Locating the crystallographic azimuth of a rotating substrate by reflection high-energy electron diffraction (RHEED) is manual at every mounting. Our earlier data-efficient neural framework achieves sub-degree accuracy for CdTe. Here, we retrain the framework, with the folding period as the only system-specific parameter, separately on 23 growth runs (structures) of (Bi,Sb)$_2$Te$_3$/Si(111) and 15 of ZnSe/GaAs(111)A. The latter were grown in a different molecular beam epitaxy (MBE) chamber from both (Bi,Sb)$_2$Te$_3$ and CdTe. With supervised training, mean errors under leave-one-structure-out evaluation reach $0.42^\circ$ for (Bi,Sb)$_2$Te$_3$/Si(111) and $0.14^\circ$ for ZnSe/GaAs(111)A, demonstrating transferability across materials and MBE chambers. We further show that the framework can be trained unsupervised (label-free), with no operator-identified reference frame in any training video. One frame manually identified in a single video calibrates the azimuth origin after training. The mean error then differs from that of supervised training by at most $0.1^\circ$ for all three materials. Label-free training thus substantially reduces the labeling effort required to adapt the framework to a new material.

## Summary (pipeline, original wording)

_No summary generated._
