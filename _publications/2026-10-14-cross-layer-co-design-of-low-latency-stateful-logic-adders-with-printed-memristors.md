---
title: "Cross-Layer Co-Design of Low-Latency Stateful Logic Adders with Printed Memristors"
collection: publications
category: preprints
permalink: /publication/2026-10-14-cross-layer-co-design-of-low-latency-stateful-logic-adders-with-printed-memristors
excerpt: "We jointly optimize device-compatible mixed stateful-logic primitives, adder sequences, and datapath architectures, supported by experiments with printed ECM memristors."
date: 2026-10-14
venue: "arXiv:2610.20109 (preprint)"
citation: "<strong>F. Seiler</strong>, K. K. Güclü, H. Hu, G. C. Marques, J. Aghassi-Hagmann, N. TaheriNejad. (2026). &quot;Cross-Layer Co-Design of Low-Latency Stateful Logic Adders with Printed Memristors.&quot; <i>arXiv:2610.20109 (preprint)</i>."
authors: "**F. Seiler**, K. K. Güclü, H. Hu, G. C. Marques, J. Aghassi-Hagmann, N. TaheriNejad"
status: "Preprint"
doi: "10.48550/arXiv.2610.20109"
publisherurl: "https://arxiv.org/abs/2610.20109"
pdfurl: "https://arxiv.org/pdf/2610.20109"
paperurl: "https://arxiv.org/pdf/2610.20109"
bibtex: |
  @misc{Seiler2026PrintedMemristors,
    author        = {Seiler, Fabian and G{\"u}cl{\"u}, Kerem Kagan and Hu, Hongrong and Marques, Gabriel Cadilha and Aghassi-Hagmann, Jasmin and TaheriNejad, Nima},
    title         = {Cross-Layer Co-Design of Low-Latency Stateful Logic Adders with Printed Memristors},
    year          = {2026},
    eprint        = {2610.20109},
    archivePrefix = {arXiv},
    primaryClass  = {cs.ET},
    url           = {https://arxiv.org/abs/2610.20109}
  }
---

**Authors:** **F. Seiler**, K. K. Güclü, H. Hu, G. C. Marques, J. Aghassi-Hagmann, N. TaheriNejad

*Fabian Seiler and Kerem Kagan Güclü contributed equally.*

**Venue:** arXiv:2610.20109 (preprint)

## Abstract

Data movement between memory and processing units remains a major bottleneck in data-centric systems. Memristive Stateful Logic (SL) addresses this problem by performing Boolean operations directly on stored resistive states. However, arithmetic efficiency depends jointly on the device-supported logic primitive set, the dependency structure of the resulting operation sequence, and its mapping to datapath architectures. While prior designs typically optimize device, logic, and architecture layers separately, we jointly consider them to co-design a stateful adder. We experimentally demonstrate a mixed MAGIC and FELIX logic primitive set on printed Electrochemical Metallization (ECM) memristors and derive a full adder sequence optimized for inter-bit carry propagation. Mapping this sequence to bit-serial, bit-parallel, and bit-pipelined datapaths reduces the latter two to 2n+6 cycles for an n-bit addition. For 32-bit addition, this requires 60-88% fewer cycles than prior SL adders. Across four representative workloads, we achieve 3.7x-16.4x speedup over prior. These results show how cross-layer co-design can translate into improved workload-level performance.

## Links

- [Publication page](https://arxiv.org/abs/2610.20109)
- [Paper (PDF)](https://arxiv.org/pdf/2610.20109)
