# openMOSCED: A Predictive Open-Source Group-Contribution Model for Neutral Molecules and Ionic Liquids

- Paper: [2612.34574](https://arxiv.org/abs/2612.34574v1)
- Authors: Simon Müller, Edgar Ivan Sanchez Medina, Priscilla Debanhi Ensley Solis
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #49 · Score: 0.2864
- Topics: Batteries

## Abstract

We introduce openMOSCED, an open-source Python package that predicts limiting activity coefficients of neutral molecules and ionic liquids (ILs) from the SMILES of solute and solvent with a group-contribution version of MOSCED. Solubility-parameter models such as MOSCED have so far treated every IL as a pseudo-component with its own parameters, which cannot be transferred to other combinations of the same ions. Here, we describe an IL as the sum of its ions. Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular compounds, including all universal constants: ion parameters combined by a mixing rule, group contribution for cations and anions, and group contribution for the molecular compounds. With the molecular-solvent data weighted four times, the ion-parameter model describes the systems of the original MOSCED at least as well as the original parameters (mean absolute error in $\lnγ^\infty$ of 0.126 vs 0.134). Averaging the acidity and basicity of an IL with ion fractions and all other parameters with volume fractions lowers the fit error of the ion-parameter model from 0.164 to 0.155 without additional parameters. Ion parameters fit the IL data almost as well as pseudo-components (0.155 vs 0.135), cation group contribution predicts unseen ILs with an error of 0.348, and the fully group-contribution model with 831 parameters predicts unseen molecules in ILs with an error of 0.302, compared with 1.246 for a solvent-mean reference. For neutral systems outside the training set of GC-MOSCED, our models have about half of its error (0.263 vs 0.510). ILs with unseen anions remain the most difficult case.

## Summary (pipeline, original wording)

- **Problem:** We introduce openMOSCED, an open-source Python package that predicts limiting activity coefficients of neutral molecules and ionic liquids (ILs) from the SMILES of solute and solvent with a group-contribution version of MOSCED.
- **Method:** We introduce openMOSCED, an open-source Python package that predicts limiting activity coefficients of neutral molecules and ionic liquids (ILs) from the SMILES of solute and solvent with a group-contribution version of MOSCED.
- **Key result:** Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular compounds, including all universal constants: ion parameters combined by a mixing rule, group contribution for cations and anions, and group contribution for the molecular compounds.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** ILs with unseen anions remain the most difficult case.
- **Datasets:** none
- **Equations (LaTeX):** $\lnγ^\infty$
- **Source:** https://arxiv.org/abs/2612.34574v1
- **Key numbers:**
  - 88 reported value — Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular (source: https://arxiv.org/abs/2612.34574v1)
  - 975 reported value — Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular (source: https://arxiv.org/abs/2612.34574v1)
  - 909 reported value — Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular (source: https://arxiv.org/abs/2612.34574v1)
  - 329 reported value — Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular (source: https://arxiv.org/abs/2612.34574v1)
  - 0.126 reported value — With the molecular-solvent data weighted four times, the ion-parameter model describes the systems of the original MOSCED at least as well as the original parameters (mean absolute error in $\lnγ^\inf (source: https://arxiv.org/abs/2612.34574v1)
  - 0.134 reported value — With the molecular-solvent data weighted four times, the ion-parameter model describes the systems of the original MOSCED at least as well as the original parameters (mean absolute error in $\lnγ^\inf (source: https://arxiv.org/abs/2612.34574v1)

## Buildability

- Method family: battery_degradation
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (battery_degradation)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (battery_degradation); +1: practical cues: efficient, open-source
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We introduce openMOSCED, an open-source Python package that predicts limiting activity coefficients of neutral molecules and ionic liquids (ILs) from the SMILES of solute and solvent with a group-contribution version of ; Here, we describe an IL as the sum of its ions.; Based on 88,975 experimental limiting activity coefficients of 909 molecular compounds and 329 ILs, published with this paper, we parameterize a sequence of models simultaneously for ILs and molecular compounds, includin
- Inputs: paper abstract and metadata; toy/synthetic inputs per template battery_degradation
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
