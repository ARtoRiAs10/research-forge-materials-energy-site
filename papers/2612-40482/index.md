# Commutative algebra decodes the structural origins of gas adsorption and diffusion in porous materials

- Paper: [2612.40482](https://arxiv.org/abs/2612.40482v1)
- Authors: Caleb Simiyu Khaemba, Kaiyue He, Chun-Long Chen, Guo-Wei Wei
- Published: 2026-12-24 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #40 · Score: 0.3145
- Topics: Composites, Superconductors, Catalysis

## Abstract

In a porous framework, gas is held by the atoms that line the pores and moves through the windows that join the cages. Here we assign every atom a mathematically defined role in forming these features, by applying the localized persistent commutative algebra of He, Suwayyid and Wei to the atoms of periodic frameworks. Three objects describe each atom as a building block: the deletion, the framework without it; the link, its interface with neighboring atoms; and the attachment, the way it is joined back into the framework. The link recovers the coordination number of most metal sites, and the attachment specifies what coordination leaves undetermined: whether an atom bridges fragments, closes a ring or completes the wall of a cage. Resolved by element and combined with the connectivity of the pore channels across unit cells, the three objects predict, from the crystal structure alone, adsorption in metal--organic frameworks (MOFs), porous polymer networks and zeolites, and diffusion in MOFs, matching or exceeding reported descriptor and pretrained models for most of the gases studied. In MOFs, adsorption is predicted first by which elements form the nodes and linkers and then by the closed shells of atoms that enclose narrow cages, and the attachment improves this prediction most for carbon dioxide. The diffusion of oxygen and nitrogen is predicted nearly independently of the elements, by the loops of atoms that frame rings and windows and by the way the channels connect. Each prediction can be traced to parts of a framework that design can change.

## Summary (pipeline, original wording)

- **Problem:** In a porous framework, gas is held by the atoms that line the pores and moves through the windows that join the cages.
- **Method:** Here we assign every atom a mathematically defined role in forming these features, by applying the localized persistent commutative algebra of He, Suwayyid and Wei to the atoms of periodic frameworks.
- **Key result:** In MOFs, adsorption is predicted first by which elements form the nodes and linkers and then by the closed shells of atoms that enclose narrow cages, and the attachment improves this prediction most for carbon dioxide.
- **Claimed novelty:** In MOFs, adsorption is predicted first by which elements form the nodes and linkers and then by the closed shells of atoms that enclose narrow cages, and the attachment improves this prediction most for carbon dioxide.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** MATH
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.40482v1

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization); +1: no reported numeric results in the abstract
- Application potential: 5/5 — baseline: potential for adaptation is plausible but unverified; +1: named datasets found; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: design, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In a porous framework, gas is held by the atoms that line the pores and moves through the windows that join the cages.; Here we assign every atom a mathematically defined role in forming these features, by applying the localized persistent commutative algebra of He, Suwayyid and Wei to the atoms of periodic frameworks.; Resolved by element and combined with the connectivity of the pore channels across unit cells, the three objects predict, from the crystal structure alone, adsorption in metal--organic frameworks (MOFs), porous polymer n; In MOFs, adsorption is predicted first by which elements form the nodes and linkers and then by the closed shells of atoms that enclose narrow cages, and the attachment improves this prediction most for carbon dioxide.; The diffusion of oxygen and nitrogen is predicted nearly independently of the elements, by the loops of atoms that frame rings and windows and by the way the channels connect.
- Inputs: paper abstract and metadata; dataset: MATH; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
