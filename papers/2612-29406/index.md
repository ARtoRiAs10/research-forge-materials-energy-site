# Bridging classically selected and quantum-sampled configuration interaction through spin projection and orbital optimization

- Paper: [2612.29406](https://arxiv.org/abs/2612.29406v1)
- Authors: Nikhil Kodali, Soham Bhandary, Debasmita Bhoumik, Dhinakaran Vinayagamurthy, Phani Motamarri
- Published: 2026-12-17 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #13 · Score: 0.3017
- Topics: Composites, Superconductors

## Abstract

Selected configuration interaction (SCI) approximates molecular electronic wavefunctions in a subset of Slater determinants, chosen classically or drawn from quantum measurements. A central challenge in SCI is achieving high accuracy within computationally tractable determinant spaces. While considerable effort has focused on improving determinant selection, a complementary approach is to improve the accuracy achievable with a given number of determinants. To this end, we introduce PrOSCI, a spin-projected, orbital-optimized SCI method that selects the important determinants from given occupation strings, alternates selection with orbital updates, adds a closed-form second-order correction to the spin-projected energy and extrapolates that energy to zero correction. Across seven representative molecular Hamiltonians, orbital optimization gives up to 4.2$\times$ lower errors in the variational energy. For iron--sulfur clusters, spin projection with the proposed correction gives up to 19$\times$ lower errors than those of the Epstein--Nesbet-corrected variational energy. Extrapolations reproduce exact [2Fe-2S] and N$_2$ energies within 0.06 millihartree. Combined with PrOSCI, heat-bath CI and TrimCI reach up to 11$\times$ and 64$\times$ lower errors in the second-order-corrected energy than in stand-alone runs. For [4Fe-4S] with $3\times10^6$ determinants, the extrapolated energy of PrOSCI lies 3.1 millihartree above the near-exact density matrix renormalization group estimate. Its second-order-corrected energy has a 1.4$\times$ lower error than that of stand-alone TrimCI from localized orbitals with the same number of determinants and 2.8$\times$ lower than that of stand-alone heat-bath CI with $9.7\times10^6$ determinants. With strings sampled from local unitary cluster Jastrow circuits on an IBM Nighthawk quantum processor, PrOSCI matches these accuracies within 0.1 millihartree.

## Summary (pipeline, original wording)

- **Problem:** A central challenge in SCI is achieving high accuracy within computationally tractable determinant spaces.
- **Method:** To this end, we introduce PrOSCI, a spin-projected, orbital-optimized SCI method that selects the important determinants from given occupation strings, alternates selection with orbital updates, adds a closed-form second-order correction to the spin-projected energy and extrapolates that energy to zero correction.
- **Key result:** A central challenge in SCI is achieving high accuracy within computationally tractable determinant spaces.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** $\times$; $\times$; $_2$
- **Source:** https://arxiv.org/abs/2612.29406v1
- **Key numbers:**
  - 4.2 reported value — Across seven representative molecular Hamiltonians, orbital optimization gives up to 4.2$\times$ lower errors in the variational energy. (source: https://arxiv.org/abs/2612.29406v1)
  - 19 reported value — For iron--sulfur clusters, spin projection with the proposed correction gives up to 19$\times$ lower errors than those of the Epstein--Nesbet-corrected variational energy. (source: https://arxiv.org/abs/2612.29406v1)
  - 0.06 reported value — Extrapolations reproduce exact [2Fe-2S] and N$_2$ energies within 0.06 millihartree. (source: https://arxiv.org/abs/2612.29406v1)
  - 11 reported value — Combined with PrOSCI, heat-bath CI and TrimCI reach up to 11$\times$ and 64$\times$ lower errors in the second-order-corrected energy than in stand-alone runs. (source: https://arxiv.org/abs/2612.29406v1)
  - 64 reported value — Combined with PrOSCI, heat-bath CI and TrimCI reach up to 11$\times$ and 64$\times$ lower errors in the second-order-corrected energy than in stand-alone runs. (source: https://arxiv.org/abs/2612.29406v1)
  - 3.1 reported value — For [4Fe-4S] with $3\times10^6$ determinants, the extrapolated energy of PrOSCI lies 3.1 millihartree above the near-exact density matrix renormalization group estimate. (source: https://arxiv.org/abs/2612.29406v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: optimization
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: To this end, we introduce PrOSCI, a spin-projected, orbital-optimized SCI method that selects the important determinants from given occupation strings, alternates selection with orbital updates, adds a closed-form second
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
