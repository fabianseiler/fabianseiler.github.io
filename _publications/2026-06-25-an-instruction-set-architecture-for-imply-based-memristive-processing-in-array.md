---
title: "An Instruction Set Architecture for IMPLY-based Memristive Processing-in-Array"
collection: publications
category: preprints
permalink: /publication/2026-06-25-an-instruction-set-architecture-for-imply-based-memristive-processing-in-array
excerpt: "An instruction-set and architectural proposal for a standalone low-power IMPLY-based memristive processing-in-array microcontroller."
date: 2026-06-25
venue: "arXiv:2606.27319 (preprint)"
citation: "L. Splittgerber, <strong>F. Seiler</strong>, N. TaheriNejad. (2026). &quot;An Instruction Set Architecture for IMPLY-based Memristive Processing-in-Array.&quot; <i>arXiv:2606.27319 (preprint)</i>."
authors: "L. Splittgerber, **F. Seiler**, N. TaheriNejad"
status: "Preprint"
doi: "10.48550/arXiv.2606.27319"
publisherurl: "https://arxiv.org/abs/2606.27319"
pdfurl: "https://arxiv.org/pdf/2606.27319"
paperurl: "https://arxiv.org/pdf/2606.27319"
bibtex: |
  @misc{Splittgerber2026ISA,
    author        = {Splittgerber, Liam and Seiler, Fabian and TaheriNejad, Nima},
    title         = {An Instruction Set Architecture for IMPLY-based Memristive Processing-in-Array},
    year          = {2026},
    eprint        = {2606.27319},
    archivePrefix = {arXiv},
    primaryClass  = {cs.ET},
    url           = {https://arxiv.org/abs/2606.27319}
  }
---

**Authors:** L. Splittgerber, **F. Seiler**, N. TaheriNejad

**Venue:** arXiv:2606.27319 (preprint)

## Abstract

The push towards expanded ultra-low-power edge computing necessitates hardware capable of operating under extremely strict energy constraints. Traditional Complementary Metal-Oxide-Semiconductor (CMOS) microcontrollers are fundamentally limited in this domain by the von Neumann bottleneck and by the static power leakage inherent to volatile memory. Memristive In-Memory Computing (IMC) offers a promising solution to these inefficiencies by unifying data storage and computation into a single non-volatile component. However, the State of the Art (SoA) predominantly focuses on accelerators designed to be a co-processor for data-intensive computation. This leaves the prospect of standalone, general-purpose IMC microcontroller architectures underexplored. This thesis proposes such an architecture tailored for ultra-low-power edge devices, alongside an instruction set closely derived from the RV32I standard. Using the IMPLY stateful logic paradigm, a complete implementation of the proposed instruction set is provided, and the novel addressing schema required to support computation in the memristive crossbar array is described as well. Then, the energy use and other circuit-level metrics of the proposed architecture are evaluated through simulation and compared against those of traditional microcontrollers. Finally, the functional viability of the design is demonstrated through an application case study, describing how the proposed design could be used in an intelligent environmental sensor node.

## Links

- [Publication page](https://arxiv.org/abs/2606.27319)
- [Paper (PDF)](https://arxiv.org/pdf/2606.27319)
