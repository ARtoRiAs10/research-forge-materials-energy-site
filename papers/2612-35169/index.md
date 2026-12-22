# A unifying approach to generative denoising and classical and quantum annealing

- Paper: [2612.35169](https://arxiv.org/abs/2612.35169v1)
- Authors: Alfredo Fiorentino, Timo Reents, Filippo Montorsi, Enrico Drigo, Giovanni Pizzi, Federico Grasselli, Nicola Marzari
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #29 · Score: 0.3061
- Topics: ML Interatomic Potentials, Solar/PV

## Abstract

Finding the optimal atomic configuration under given thermodynamic or chemical conditions is a central challenge in materials science. A wide range of approaches has been proposed for this task, from simulated and quantum annealing to score-based denoising with generative models. However, no method is considered universally optimal, and systematic comparisons are often lacking, limiting our ability to understand, select, and improve these strategies. In this work, we propose a unifying perspective on annealing and denoising methods through a twofold analysis. First, we highlight their common adiabatic structure by using the mapping between the Fokker--Planck equation and an imaginary-time quantum evolution, whose Hamiltonian depends on the control parameter of each method. This unified adiabatic framework allows us to identify qualitative differences between the methods and to design more efficient control-parameter schedules for illustrative problems. Second, we analyze the properties of the force field driving the optimization. Simulated annealing, quantum annealing, and simulated quantum annealing rely on the Born--Oppenheimer potential, whereas score-based generative models are driven by the score, a data-dependent pseudo-force field. Taking silicon recrystallization as a challenging test case, we characterize the ruggedness of the score field and of a machine-learning interatomic potential through an analysis of local minima and diffusivity. This twofold analysis paves the way toward systematic improvements of control-parameter schedules and toward an informed choice of the most suitable landscape.

## Summary (pipeline, original wording)

- **Problem:** Finding the optimal atomic configuration under given thermodynamic or chemical conditions is a central challenge in materials science.
- **Method:** In this work, we propose a unifying perspective on annealing and denoising methods through a twofold analysis.
- **Key result:** However, no method is considered universally optimal, and systematic comparisons are often lacking, limiting our ability to understand, select, and improve these strategies.
- **Claimed novelty:** First, we highlight their common adiabatic structure by using the mapping between the Fokker--Planck equation and an imaginary-time quantum evolution, whose Hamiltonian depends on the control parameter of each method.
- **Confidence:** 0.75
- **Unsupported claims flagged:** none
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** However, no method is considered universally optimal, and systematic comparisons are often lacking, limiting our ability to understand, select, and improve these strategies.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35169v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient, design, control
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: In this work, we propose a unifying perspective on annealing and denoising methods through a twofold analysis.; First, we highlight their common adiabatic structure by using the mapping between the Fokker--Planck equation and an imaginary-time quantum evolution, whose Hamiltonian depends on the control parameter of each method.; Second, we analyze the properties of the force field driving the optimization.; Simulated annealing, quantum annealing, and simulated quantum annealing rely on the Born--Oppenheimer potential, whereas score-based generative models are driven by the score, a data-dependent pseudo-force field.; Taking silicon recrystallization as a challenging test case, we characterize the ruggedness of the score field and of a machine-learning interatomic potential through an analysis of local minima and diffusivity.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
