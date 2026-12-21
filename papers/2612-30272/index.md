# A site-resolved representation for language-model reasoning on large crystals

- Paper: [2612.30272](https://arxiv.org/abs/2612.30272v1)
- Authors: Jaehwan Choi, Kunik Jang, Yousung Jung
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.2665
- Topics: Batteries

## Abstract

Language-model agents can design materials, yet they struggle to interpret atomic arrangements in large crystals. Here we introduce Crystal Society, a site-resolved dual representation built on a periodic crystal graph. Each atom's simulation index links deterministic geometric measurements to a chemical observation written by a lightweight language model. Bonded atoms exchange these observations. A downstream language model achieved 99.1% atom-set F1 across 96 queries at the 3,200-atom target. LLM annotations raised local-environment macro F1 from 79.0% to 83.7%. The model identified element-specific changes in coordination shells more accurately with the target atom's observation (65.1%) than with another's (44.6%). Shuffling the sources of neighborhood labels reduced boundary macro F1 from 72.2% to 42.3%. Atom indices guided trajectory analysis and first-principles force calculations. With deterministic and LLM-assisted site selection, fine-tuning reduced force errors on held-out defects in eight and seven of ten materials, respectively.

## Summary (pipeline, original wording)

- **Problem:** Language-model agents can design materials, yet they struggle to interpret atomic arrangements in large crystals.
- **Method:** Here we introduce Crystal Society, a site-resolved dual representation built on a periodic crystal graph.
- **Key result:** A downstream language model achieved 99.1% atom-set F1 across 96 queries at the 3,200-atom target.
- **Claimed novelty:** Atom indices guided trajectory analysis and first-principles force calculations.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.30272v1
- **Key numbers:**
  - 99.1 reported value (%) — A downstream language model achieved 99.1% atom-set F1 across 96 queries at the 3,200-atom target. (source: https://arxiv.org/abs/2612.30272v1)
  - 96 reported value — A downstream language model achieved 99.1% atom-set F1 across 96 queries at the 3,200-atom target. (source: https://arxiv.org/abs/2612.30272v1)
  - 200 reported value — A downstream language model achieved 99.1% atom-set F1 across 96 queries at the 3,200-atom target. (source: https://arxiv.org/abs/2612.30272v1)
  - 79.0 reported value (%) — LLM annotations raised local-environment macro F1 from 79.0% to 83.7%. (source: https://arxiv.org/abs/2612.30272v1)
  - 83.7 reported value (%) — LLM annotations raised local-environment macro F1 from 79.0% to 83.7%. (source: https://arxiv.org/abs/2612.30272v1)
  - 65.1 reported value (%) — The model identified element-specific changes in coordination shells more accurately with the target atom's observation (65.1%) than with another's (44.6%). (source: https://arxiv.org/abs/2612.30272v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: design
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here we introduce Crystal Society, a site-resolved dual representation built on a periodic crystal graph.; Each atom's simulation index links deterministic geometric measurements to a chemical observation written by a lightweight language model.; Atom indices guided trajectory analysis and first-principles force calculations.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
