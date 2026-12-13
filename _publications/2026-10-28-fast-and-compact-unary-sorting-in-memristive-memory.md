---
title: "Fast and Compact Unary Sorting in Memristive Memory"
collection: publications
category: conferences
permalink: /publication/2026-01-01-fast-and-compact-unary-sorting-in-memristive-memory
excerpt: "A mixed-logic approach to efficient unary sorting within memristive memory, targeting compact compare-and-swap implementations."
date: 2026-10-28
venue: "Cross-Disciplinary Conference on Memory-Centric Computing (CCMCC)"
citation: "<strong>F. Seiler</strong>, N. TaheriNejad, M. H. Najafi. (2026). &quot;Fast and Compact Unary Sorting in Memristive Memory.&quot; <i>Cross-Disciplinary Conference on Memory-Centric Computing (CCMCC 2026)</i>."
authors: "**F. Seiler**, N. TaheriNejad, M. H. Najafi"
pdfurl: "https://eclectx.org/Publications/C80.pdf"
paperurl: "https://eclectx.org/Publications/C80.pdf"
bibtex: |
  @inproceedings{Seiler2026CCMCC,
    author    = {F. Seiler and N. TaheriNejad and M. H. Najafi},
    title     = {Fast and Compact Unary Sorting in Memristive Memory},
    booktitle = {IEEE International Cross-Disciplinary Conference on Memory-Centric Computing (CCMCC)},
    pages     = {1--7},
    year      = {2026}
  }
---

**Authors:** **F. Seiler**, N. TaheriNejad, M. H. Najafi

**Venue:** Cross-Disciplinary Conference on Memory-Centric Computing (CCMCC 2026)

## Abstract

Sorting is a fundamental operation in many data-intensive applications, yet conventional architectures are limited by the cost of data movement between memory and processing units. In-Memory Computing (IMC) mitigates this bottleneck by executing logic directly within memory arrays. However, emerging memory devices exhibit significant variability and switching non-idealities, motivating the use of unconventional paradigms such as unary (stochastic) computing, which offers inherent fault tolerance. Recent work has demonstrated unary sorting in memristive memory using MAGIC NOR and NOT operations. This approach incurs logic decomposition overhead and imposes restrictive device-level requirements. This work proposes an improved memristive unary sorting architecture based on FELIX OR and NAND stateful logic primitives. By directly mapping unary maximum and minimum operations to OR- and NAND-based realizations, the proposed Compare-and-Swap (CAS) unit reduces logic depth, temporary storage, and initialization overhead. SPICE simulations demonstrate reductions of 28.6% in latency, 27.5% in energy consumption, and 20% in area compared to the State-of-the-Art (SoA) unary sorting architecture. Application-level evaluation using a 3 × 3 median filter further demonstrates improved robustness under increasing operation failure rates, while comparable binary sorting approaches exhibit significantly degraded output quality due to their higher sensitivity to device-level errors. These results highlight the potential of combining unary computing with richer stateful logic primitives for efficient and reliable memristive IMC systems.

## Links

- [EclectX publications](https://eclectx.org/publications.html)
