# Symmetry-Exact Wannier Functions and Band Topology

- Paper: [2612.38492](https://arxiv.org/abs/2612.38492v1)
- Authors: Junfeng Qiao, Giovanni Cistaro, Nicola Marzari
- Published: 2026-12-23 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #43 · Score: 0.3065
- Topics: Superconductors

## Abstract

Maximally localized Wannier functions provide an exact mapping of the extended Bloch states of a crystal into localized orbitals, with broad applications to chemical analysis, topological properties, model Hamiltonians, and high-accuracy interpolations. However, they are not bound to respect crystal symmetries; this is a major shortcoming for electronic and topological analysis. Here, we show how to derive symmetry-exact Wannier functions over the gauges that realize a target band representation. In addition, we introduce the quartic spread as a new localization functional that reveals obstructions invisible to symmetry eigenvalues, such as the $\mathbb Z_2$ phases of the Kane-Mele model or Bi$_2$Se$_3$ under time reversal alone. The approach also identifies fragile topology, as in CsAu$_3$S$_2$, where adding trivial bands removes the obstruction. Finally, Wannier functions are obtained and operators are interpolated within the irreducible Brillouin zone alone, while protected degeneracies and Berry-curvature symmetry stay exact.

## Summary (pipeline, original wording)

- **Problem:** However, they are not bound to respect crystal symmetries; this is a major shortcoming for electronic and topological analysis.
- **Method:** Here, we show how to derive symmetry-exact Wannier functions over the gauges that realize a target band representation.
- **Key result:** In addition, we introduce the quartic spread as a new localization functional that reveals obstructions invisible to symmetry eigenvalues, such as the $\mathbb Z_2$ phases of the Kane-Mele model or Bi$_2$Se$_3$ under time reversal alone.
- **Claimed novelty:** In addition, we introduce the quartic spread as a new localization functional that reveals obstructions invisible to symmetry eigenvalues, such as the $\mathbb Z_2$ phases of the Kane-Mele model or Bi$_2$Se$_3$ under time reversal alone.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, they are not bound to respect crystal symmetries; this is a major shortcoming for electronic and topological analysis.
- **Datasets:** MATH
- **Equations (LaTeX):** $\mathbb Z_2$; $_2$; $_3$
- **Source:** https://arxiv.org/abs/2612.38492v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: application
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we show how to derive symmetry-exact Wannier functions over the gauges that realize a target band representation.; In addition, we introduce the quartic spread as a new localization functional that reveals obstructions invisible to symmetry eigenvalues, such as the $\mathbb Z_2$ phases of the Kane-Mele model or Bi$_2$Se$_3$ under tim; Finally, Wannier functions are obtained and operators are interpolated within the irreducible Brillouin zone alone, while protected degeneracies and Berry-curvature symmetry stay exact.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
