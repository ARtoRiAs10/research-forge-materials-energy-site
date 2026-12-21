# Qusager, An Agentic Workflow for Coupled Heat and Charge Transport

- Paper: [2612.29606](https://arxiv.org/abs/2612.29606v1)
- Authors: Mohamed Nawwar, Dibyata Rout, Stephen D. Wilson, Bolin Liao
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #17 · Score: 0.2880
- Topics: Thermal Materials

## Abstract

AI agents are beginning to run transport experiments and interpret their results. Yet the conclusions drawn by language models can vary between runs and are difficult to reconstruct. These experiments have also measured mostly electrical properties, which often cannot distinguish mechanisms that produce similar resistivity. Distinguishing them requires the thermal and thermoelectric response interpreted through one physical model that accounts for every measured coefficient. Here we present Qusager, a workflow for coupled heat and charge transport in which AI agents coordinate first-principles calculations, literature mining, experimental measurements and analysis, while deterministic code fits the data and classifies each candidate mechanism by a fixed rule. We applied Qusager to CeCd$_3$P$_3$, a layered compound with conflicting reports of its transport. The workflow placed the crystal near the metal-insulator threshold and provisionally supported ionized-impurity and polar-optical scattering. It left a field-induced drop in the thermal conductivity unexplained, rather than forcing it onto a magnetic mechanism, and proposed an experiment to identify its origin. In a blinded benchmark of 17 synthetic transport cases, language models working alone, taken together, made false claims of support in every type of case, whereas Qusager made them only when the underlying physics lay outside its candidate models. Across repeated analyses, Qusager reproduced 93% of its classifications, compared with 54-66% for the two standalone language models tested. These results show how physical constraints and predefined criteria can reduce false claims and improve the reproducibility of AI-assisted experimental inference.

## Summary (pipeline, original wording)

- **Problem:** AI agents are beginning to run transport experiments and interpret their results.
- **Method:** Here we present Qusager, a workflow for coupled heat and charge transport in which AI agents coordinate first-principles calculations, literature mining, experimental measurements and analysis, while deterministic code fits the data and classifies each candidate mechanism by a fixed rule.
- **Key result:** We applied Qusager to CeCd$_3$P$_3$, a layered compound with conflicting reports of its transport.
- **Claimed novelty:** Here we present Qusager, a workflow for coupled heat and charge transport in which AI agents coordinate first-principles calculations, literature mining, experimental measurements and analysis, while deterministic code fits the data and classifies each candidate mechanism by a fixed rule.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $_3$; $_3$
- **Source:** https://arxiv.org/abs/2612.29606v1
- **Key numbers:**
  - 17 reported value — In a blinded benchmark of 17 synthetic transport cases, language models working alone, taken together, made false claims of support in every type of case, whereas Qusager made them only when the under (source: https://arxiv.org/abs/2612.29606v1)
  - 93 reported value (%) — Across repeated analyses, Qusager reproduced 93% of its classifications, compared with 54-66% for the two standalone language models tested. (source: https://arxiv.org/abs/2612.29606v1)
  - 54 reported value — Across repeated analyses, Qusager reproduced 93% of its classifications, compared with 54-66% for the two standalone language models tested. (source: https://arxiv.org/abs/2612.29606v1)
  - 66 reported value (%) — Across repeated analyses, Qusager reproduced 93% of its classifications, compared with 54-66% for the two standalone language models tested. (source: https://arxiv.org/abs/2612.29606v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Yet the conclusions drawn by language models can vary between runs and are difficult to reconstruct.; Here we present Qusager, a workflow for coupled heat and charge transport in which AI agents coordinate first-principles calculations, literature mining, experimental measurements and analysis, while deterministic code f; We applied Qusager to CeCd$_3$P$_3$, a layered compound with conflicting reports of its transport.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
