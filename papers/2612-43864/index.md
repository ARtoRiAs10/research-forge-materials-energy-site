# Parent grain reconstruction by energy minimisation

- Paper: [2612.43864](https://arxiv.org/abs/2612.43864v1)
- Authors: Ralf Hielscher
- Published: 2026-12-27 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We formulate parent grain reconstruction from electron backscatter diffraction (EBSD) maps as an optimisation problem. We propose two energy functionals that measure how well a parent microstructure explains the measured child map and how plausible it is in itself. The neighbour energy chooses among the parent orientations that each child grain admits. It favours agreement along shared boundaries and lets the orientation turn gradually. The region energy fits one orientation per region and balances the misfit of its child grains against the length of its boundary. Where parents contain annealing twins, it first finds each grain together with its twins and then separates them. Both energies favour twin boundaries along the trace of the twin plane, and an optional last step refines them pixel by pixel. We test both on 249 maps with a known reference. In 25 of them, from heating-stage experiments on bainitic and martensitic steels, the austenite had been mapped on the same area before it transformed. Another 24 are public maps of six bainitic or martensitic steels, cobalt and a titanium alloy, recorded after the transformation. There we hid the retained parent phase as the reference. The other 200 simulate laths that grow in twinned austenite grains. On average, both energies recover the measured and the simulated parent orientations more accurately than the variant graph method, an established approach that clusters candidate parent orientations. The neighbour energy is also ahead of this method on every material with a hidden parent phase. It takes only seconds on maps with tens of thousands of child grains and is our recommended starting point. The pixel step improves both reconstructions further where the parent grains are twinned.

## Summary (pipeline, original wording)

_No summary generated._
