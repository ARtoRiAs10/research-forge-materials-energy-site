# EMBRACE: Reformulating tensor coupling in equivariant interatomic potentials for efficient atomistic simulations

- Paper: [2612.46233](https://arxiv.org/abs/2612.46233v1)
- Authors: Minwoo Kim, Yousung Jung
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #37 · Score: 0.3152
- Topics: ML Interatomic Potentials

## Abstract

Machine learning interatomic potentials (MLIPs) have expanded system sizes and timescales accessible to accurate atomistic simulations, enabling microscopic descriptions of macroscopic molecular and material properties. Although equivariant representations systematically describe atomic geometry, spherical tensor product costs hinder accurate, fast and stable simulations of large, complex systems. We introduce EMBRACE, which separates angular resolution from the degree of directional tensor coupling. An exact factorization of irreducible Cartesian tensor products reuses shared contractions without changing the retained equivariant maps, while higher degree invariant projections encode finer angular correlations in scalar messages. On 3BPA, hybrid coupling approaches full tensor product force accuracy at substantially lower evaluation cost. Hybrid coupling also achieves high accuracy for both forces and liquid water polarizability in NequIP, demonstrating its transferability beyond EMBRACE. Across molecular and material benchmarks, EMBRACE supports accurate, fast and stable dynamics beyond training conditions and extends to a universal potential for demanding materials simulations.

## Summary (pipeline, original wording)

- **Problem:** Machine learning interatomic potentials (MLIPs) have expanded system sizes and timescales accessible to accurate atomistic simulations, enabling microscopic descriptions of macroscopic molecular and material properties.
- **Method:** We introduce EMBRACE, which separates angular resolution from the degree of directional tensor coupling.
- **Key result:** On 3BPA, hybrid coupling approaches full tensor product force accuracy at substantially lower evaluation cost.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.46233v1

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: efficient, benchmark, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce EMBRACE, which separates angular resolution from the degree of directional tensor coupling.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
