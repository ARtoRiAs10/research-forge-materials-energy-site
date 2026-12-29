# A Unified Multi-Material Structure-to-Property Framework: An Adaptive and Transferable Machine Learning Approach

- Paper: [2612.44679](https://arxiv.org/abs/2612.44679v1)
- Authors: James Bowbrick Smith, Mark J. Whiting, Tanmoy Chatterjee, Kosala Bandara, Martin Weismann, Hamid Attar, Andy Harris, Iman Mohagheghian
- Published: 2026-12-28 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3123
- Topics: Solar/PV

## Abstract

Topology optimisation of micro-architected materials often requires repeated computational homogenisation, making large-scale design exploration computationally expensive. Although machine-learning surrogates have shown promise for accelerating property prediction, most remain restricted to narrow material domains and require retraining when applied to new material systems. Here, we present a unified machine-learning framework for predicting the elastic properties of physically realisable two-phase micro-architectures spanning eight engineering material classes. A database of 87,473 unique micro-architectures was combined with computational homogenisation across a broad materials design space defined by Young's modulus and Poisson's ratio. A Convolutional Neural Network was developed to learn the relationship between topology, constituent material properties, and homogenised elastic response within a single global model. Three generalisation strategies were investigated: localised material-class models, a global grid model covering the full materials space, and an accelerated model incorporating adaptive sampling, progressive learning, and early stopping. The accelerated model achieved a minimum evaluation accuracy of $R^2 = 0.940$ with an average accuracy of $R^2 = 0.988$ while reducing the training data requirements to only 15 GB. Additional studies showed that the accelerated model was able to predict the performance of unseen topologies and materials. These results demonstrate that broad cross-class generalisation, topology-level generalisation, and high computational efficiency, a 99.5% reduction in evaluation time relative to computational homogenisation, are simultaneously attainable, providing a route towards transferable structure-to-property mapping for multiscale topology optimisation and materials design.

## Summary (pipeline, original wording)

- **Problem:** Topology optimisation of micro-architected materials often requires repeated computational homogenisation, making large-scale design exploration computationally expensive.
- **Method:** Here, we present a unified machine-learning framework for predicting the elastic properties of physically realisable two-phase micro-architectures spanning eight engineering material classes.
- **Key result:** A database of 87,473 unique micro-architectures was combined with computational homogenisation across a broad materials design space defined by Young's modulus and Poisson's ratio.
- **Claimed novelty:** Although machine-learning surrogates have shown promise for accelerating property prediction, most remain restricted to narrow material domains and require retraining when applied to new material systems.
- **Confidence:** 0.95
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Although machine-learning surrogates have shown promise for accelerating property prediction, most remain restricted to narrow material domains and require retraining when applied to new material systems.
- **Datasets:** none
- **Equations (LaTeX):** $R^2 = 0.940$; $R^2 = 0.988$
- **Source:** https://arxiv.org/abs/2612.44679v1
- **Key numbers:**
  - 87 reported value — A database of 87,473 unique micro-architectures was combined with computational homogenisation across a broad materials design space defined by Young's modulus and Poisson's ratio. (source: https://arxiv.org/abs/2612.44679v1)
  - 473 reported value — A database of 87,473 unique micro-architectures was combined with computational homogenisation across a broad materials design space defined by Young's modulus and Poisson's ratio. (source: https://arxiv.org/abs/2612.44679v1)
  - 0.94 reported value — The accelerated model achieved a minimum evaluation accuracy of $R^2 = 0.940$ with an average accuracy of $R^2 = 0.988$ while reducing the training data requirements to only 15 GB. (source: https://arxiv.org/abs/2612.44679v1)
  - 0.988 reported value — The accelerated model achieved a minimum evaluation accuracy of $R^2 = 0.940$ with an average accuracy of $R^2 = 0.988$ while reducing the training data requirements to only 15 GB. (source: https://arxiv.org/abs/2612.44679v1)
  - 15 reported value (GB) — The accelerated model achieved a minimum evaluation accuracy of $R^2 = 0.940$ with an average accuracy of $R^2 = 0.988$ while reducing the training data requirements to only 15 GB. (source: https://arxiv.org/abs/2612.44679v1)
  - 99.5 reported value (%) — These results demonstrate that broad cross-class generalisation, topology-level generalisation, and high computational efficiency, a 99.5% reduction in evaluation time relative to computational homoge (source: https://arxiv.org/abs/2612.44679v1)

## Buildability

- Method family: property_predictor
- Reproducibility difficulty: 3/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; -1: matches a domain prototype template (property_predictor)
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: aligned with a practical prototype template (property_predictor); +1: practical cues: design, surrogate, prediction
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Here, we present a unified machine-learning framework for predicting the elastic properties of physically realisable two-phase micro-architectures spanning eight engineering material classes.; A database of 87,473 unique micro-architectures was combined with computational homogenisation across a broad materials design space defined by Young's modulus and Poisson's ratio.
- Inputs: paper abstract and metadata; toy/synthetic inputs per template property_predictor
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
