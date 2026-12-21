# Geometrical, transport and mechanical tortuosities of digital porous rocks: correlations and their limits

- Paper: [2612.30346](https://arxiv.org/abs/2612.30346v1)
- Authors: Alexandre Sac-Morane, Maria Olarte-Garzon, Jean-Michel Pereira, Philipp Braun
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #15 · Score: 0.2939
- Topics: Composites, Thermal Materials

## Abstract

Tortuosity is a key descriptor of transport in porous media, but its extension to mechanical and coupled hydro-thermo-mechanical properties remains insufficiently explored. This study introduces and evaluates physics-based tortuosity indices for transport, elastic, and thermo-mechanical properties of synthetic porous geomaterials. A database of two-phase microstructures is generated using several morphological algorithms and analysed within a digital rock physics framework. Geometrical tortuosities of the pore and solid phases are computed using a fast marching method, whereas effective permeability, thermal conductivity, elastic stiffness, and thermo-mechanical coupling coefficients are obtained from a greyscale FFT-based homogenization scheme. The results show that pore and solid geometrical tortuosities are mutually constrained by the connectivity of the two phases. Within individual microstructure groups, geometrical tortuosity correlates with physical tortuosity, demonstrating that effective transport and mechanical properties are governed by the organization of the active phase. A strong linear correlation is found between thermal and stiffness-based physical tortuosities, indicating that thermal conductivity may serve as a proxy for mechanical stiffness in microstructurally similar porous rocks. This correlation weakens for highly tortuous solid networks, where local mechanical and thermal fields become increasingly misaligned. The proposed framework therefore provides both a microstructural interpretation of thermo-mechanical property correlations and a basis for assessing their range of validity in porous media characterization.

## Summary (pipeline, original wording)

- **Problem:** Tortuosity is a key descriptor of transport in porous media, but its extension to mechanical and coupled hydro-thermo-mechanical properties remains insufficiently explored.
- **Method:** This study introduces and evaluates physics-based tortuosity indices for transport, elastic, and thermo-mechanical properties of synthetic porous geomaterials.
- **Key result:** The proposed framework therefore provides both a microstructural interpretation of thermo-mechanical property correlations and a basis for assessing their range of validity in porous media characterization.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Tortuosity is a key descriptor of transport in porous media, but its extension to mechanical and coupled hydro-thermo-mechanical properties remains insufficiently explored.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30346v1

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, fast
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The results show that pore and solid geometrical tortuosities are mutually constrained by the connectivity of the two phases.; Within individual microstructure groups, geometrical tortuosity correlates with physical tortuosity, demonstrating that effective transport and mechanical properties are governed by the organization of the active phase.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
