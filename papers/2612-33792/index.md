# Rate Is Not Transport: Proton-Transfer Correlations Limit Hydroxide Diffusion under Water Scarcity

- Paper: [2612.33792](https://arxiv.org/abs/2612.33792v1)
- Authors: Muhammad Nawaz Qaisrani, Jonas Hänseroth, Mark E. Tuckerman, Christian Dreßler
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #9 · Score: 0.3826
- Topics: ML Interatomic Potentials, Batteries

## Abstract

Hydroxide ions move through water largely by proton transfer, but successive transfers often cancel one another. Such cancellation may matter most where water is scarce, as in concentrated alkaline electrolytes and poorly hydrated anion-exchange membranes (AEMs), where hydroxide diffusion slows sharply. It is unclear how much of this slowdown comes from less frequent transfers and how much from stronger cancellation. We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydration levels (lambda = 5-50 aqueous oxygens per cationic group, 350 K). We compute the effective correlation factor of structural diffusion, f_eff, which equals one for uncorrelated transfers and falls below one when later transfers undo earlier ones. As water content decreases, total hydroxide diffusion falls about 14-fold in both systems. Transfer rates fall by only 24% in KOH and 8.5% in the AEM, whereas f_eff decreases by 86% and 84%, respectively. Grouping repeated proton exchanges between the same two oxygens into pair residences shows why: as alternative hydrogen-bond partners disappear, the hydroxide moves to a new oxygen pair two to three times less often, and the probability that it returns to the pair it has just left rises from 33% to 65% in KOH and from 30% to 56% in the AEM. Although f_eff changes six- to sevenfold with water content, the solution and membrane values differ by only 9-25%. Thus the amount of water, more than what replaces it, controls how far hydroxide moves.

## Summary (pipeline, original wording)

- **Problem:** Hydroxide ions move through water largely by proton transfer, but successive transfers often cancel one another.
- **Method:** Such cancellation may matter most where water is scarce, as in concentrated alkaline electrolytes and poorly hydrated anion-exchange membranes (AEMs), where hydroxide diffusion slows sharply.
- **Key result:** We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydration levels (lambda = 5-50 aqueous oxygens per cationic group, 350 K).
- **Claimed novelty:** We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydration levels (lambda = 5-50 aqueous oxygens per cationic group, 350 K).
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.33792v1
- **Key numbers:**
  - 0.56 reported value — We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydr (source: https://arxiv.org/abs/2612.33792v1)
  - 17.89 reported value (M) — We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydr (source: https://arxiv.org/abs/2612.33792v1)
  - 333 reported value (K) — We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydr (source: https://arxiv.org/abs/2612.33792v1)
  - 50 reported value — We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydr (source: https://arxiv.org/abs/2612.33792v1)
  - 350 reported value (K) — We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydr (source: https://arxiv.org/abs/2612.33792v1)
  - 14 reported value — As water content decreases, total hydroxide diffusion falls about 14-fold in both systems. (source: https://arxiv.org/abs/2612.33792v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Hydroxide ions move through water largely by proton transfer, but successive transfers often cancel one another.; We analyze multi-nanosecond simulations with machine-learned interatomic potentials of near first-principles accuracy for aqueous KOH at six concentrations (0.56-17.89 M, 333 K) and an AEM at six hydration levels (lambda; We compute the effective correlation factor of structural diffusion, f_eff, which equals one for uncorrelated transfers and falls below one when later transfers undo earlier ones.; Transfer rates fall by only 24% in KOH and 8.5% in the AEM, whereas f_eff decreases by 86% and 84%, respectively.; Although f_eff changes six- to sevenfold with water content, the solution and membrane values differ by only 9-25%.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
