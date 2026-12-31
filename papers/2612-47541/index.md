# MagLM: A Domain-Adapted Large Language Model Framework for Magnetic-Property Prediction and Inverse Design

- Paper: [2612.47541](https://arxiv.org/abs/2612.47541v1)
- Authors: Aditya Chopra, Nikolai Silkin, Ajay Kumar, Yaroslav Mudryk, Anis Biswas, Prashant Singh
- Published: 2026-12-30 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #39 · Score: 0.3136
- Topics: Batteries

## Abstract

Predictive design of magnetic materials requires models that connect composition and crystal structure to magnetic performance while accounting for the variability of experimental data. We present MagLM, a domain-adapted framework built on an open-weight large language model, for magnetic-property prediction and inverse design. Four open-weight LLM configurations were evaluated on 22,597 observation-property records, with test partitions grouped by composition and measurement source. On test records yielding valid predictions from both models, multitask fine-tuning reduced mean absolute error (MAE) by 63.6-95.4% relative to the pretrained model. MAEs were 83.15 K for Curie temperature ($R^2 = 0.729$), 22.13 A m$^2$/kg for mass-specific saturation magnetization ($R^2 = 0.584$), and 47.75 kJ/m$^3$ for maximum energy product ($R^2 = 0.570$). Structural conditioning produced no statistically resolved improvement over composition-only specialists, whereas multitask learning lowered the maximum-energy-product MAE by 20 kJ/m$^3$ relative to the structure-enriched specialist (95% CI: 4.45-35.78 kJ/m$^3$). For synthesized Er$_{2-x}$Yb$_x$In ($x = 0, 0.5, 1.0$), predicted Curie temperatures were 54, 18, and 1.7 K, compared with measured values of 47, 16, and 4 K, reproducing the suppression of magnetic ordering with Yb substitution. In inverse design targeting a Curie temperature of 600 K, all evaluated formulas were valid, and 139 of 140 draws satisfied the requested crystal system. MagLM thus provides a framework for quantitative property inference and constrained candidate generation, although phase stability and target-property attainment of generated candidates require independent validation.

## Summary (pipeline, original wording)

- **Problem:** Predictive design of magnetic materials requires models that connect composition and crystal structure to magnetic performance while accounting for the variability of experimental data.
- **Method:** We present MagLM, a domain-adapted framework built on an open-weight large language model, for magnetic-property prediction and inverse design.
- **Key result:** Four open-weight LLM configurations were evaluated on 22,597 observation-property records, with test partitions grouped by composition and measurement source.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $R^2 = 0.729$; $^2$; $R^2 = 0.584$
- **Source:** https://arxiv.org/abs/2612.47541v1
- **Key numbers:**
  - 22 reported value — Four open-weight LLM configurations were evaluated on 22,597 observation-property records, with test partitions grouped by composition and measurement source. (source: https://arxiv.org/abs/2612.47541v1)
  - 597 reported value — Four open-weight LLM configurations were evaluated on 22,597 observation-property records, with test partitions grouped by composition and measurement source. (source: https://arxiv.org/abs/2612.47541v1)
  - 63.6 reported value — On test records yielding valid predictions from both models, multitask fine-tuning reduced mean absolute error (MAE) by 63.6-95.4% relative to the pretrained model. (source: https://arxiv.org/abs/2612.47541v1)
  - 95.4 reported value (%) — On test records yielding valid predictions from both models, multitask fine-tuning reduced mean absolute error (MAE) by 63.6-95.4% relative to the pretrained model. (source: https://arxiv.org/abs/2612.47541v1)
  - 83.15 reported value (K) — MAEs were 83.15 K for Curie temperature ($R^2 = 0.729$), 22.13 A m$^2$/kg for mass-specific saturation magnetization ($R^2 = 0.584$), and 47.75 kJ/m$^3$ for maximum energy product ($R^2 = 0.570$). (source: https://arxiv.org/abs/2612.47541v1)
  - 0.729 reported value — MAEs were 83.15 K for Curie temperature ($R^2 = 0.729$), 22.13 A m$^2$/kg for mass-specific saturation magnetization ($R^2 = 0.584$), and 47.75 kJ/m$^3$ for maximum energy product ($R^2 = 0.570$). (source: https://arxiv.org/abs/2612.47541v1)

## Buildability

- Method family: crystal_featurization
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (crystal_featurization)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (crystal_featurization); +1: practical cues: design, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We present MagLM, a domain-adapted framework built on an open-weight large language model, for magnetic-property prediction and inverse design.; Four open-weight LLM configurations were evaluated on 22,597 observation-property records, with test partitions grouped by composition and measurement source.; On test records yielding valid predictions from both models, multitask fine-tuning reduced mean absolute error (MAE) by 63.6-95.4% relative to the pretrained model.; Structural conditioning produced no statistically resolved improvement over composition-only specialists, whereas multitask learning lowered the maximum-energy-product MAE by 20 kJ/m$^3$ relative to the structure-enriche
- Inputs: paper abstract and metadata; toy/synthetic inputs per template crystal_featurization
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
