# Geometric construction of atomic clusters: a unified shell formalism implemented in AtomClusterForge

- Paper: [2612.35206](https://arxiv.org/abs/2612.35206v1)
- Authors: Silvia Fasce, Mattia Piero Rossi, Diana Nelli, Riccardo Ferrando
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #45 · Score: 0.2891
- Topics: ML Interatomic Potentials

## Abstract

We extend a geometric formalism developed for icosahedral aggregates to provide a unified description of shell construction and assembly across several structural families. Individual shells are obtained by cutting and folding nets from two-dimensional lattices, and shell sequences within each family are represented by paths on the corresponding lattice. The approach is generalized to decahedral, octahedral, tetrahedral, rhombic dodecahedral, and cubic geometries. It recovers standard packing sequences as special cases and accommodates generalized shell architectures, with atomic species, nearest-neighbor distances, and truncations specified separately for each shell. The formalism is implemented in the AtomClusterForge software, which also groups symmetry-equivalent atomic sites to support subsequent chemical decoration preserving the cluster symmetry. In addition, we present complementary geometric methods that do not rely on shell-by-shell assembly. These methods generate asymmetric singly twinned clusters, fivefold twins with separately controlled sectors, asymmetric FCC truncated octahedra, and BCC-FCC core-shell architectures with independent truncations of the core and FCC pyramids. These constructions provide reference structures and initial configurations for atomistic simulations, enabling systematic investigation of cluster architecture, composition, and asymmetry. The resulting structural models can also support the interpretation of transmission electron microscopy images and inform the design of new nanomaterials.

## Summary (pipeline, original wording)

- **Problem:** We extend a geometric formalism developed for icosahedral aggregates to provide a unified description of shell construction and assembly across several structural families.
- **Method:** In addition, we present complementary geometric methods that do not rely on shell-by-shell assembly.
- **Key result:** The resulting structural models can also support the interpretation of transmission electron microscopy images and inform the design of new nanomaterials.
- **Claimed novelty:** The resulting structural models can also support the interpretation of transmission electron microscopy images and inform the design of new nanomaterials.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35206v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We extend a geometric formalism developed for icosahedral aggregates to provide a unified description of shell construction and assembly across several structural families.; Individual shells are obtained by cutting and folding nets from two-dimensional lattices, and shell sequences within each family are represented by paths on the corresponding lattice.; In addition, we present complementary geometric methods that do not rely on shell-by-shell assembly.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
