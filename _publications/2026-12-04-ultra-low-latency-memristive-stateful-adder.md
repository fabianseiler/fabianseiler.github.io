---
title: "Ultra-Low-Latency Memristive Stateful Adder"
collection: publications
category: preprints
permalink: /publication/2026-12-04-ultra-low-latency-memristive-stateful-adder/
date: 2026-12-04
venue: "arXiv:2612.07773 (preprint)"
authors: "Gulafshan, **F. Seiler**, N. TaheriNejad"
status: "Preprint"
excerpt: "Two latency-optimized ripple-carry adders based on multi-output and weighted minority-logic primitives for memristive in-memory computing."
citation: 'Gulafshan, <strong>F. Seiler</strong>, N. TaheriNejad, &quot;Ultra-Low-Latency Memristive Stateful Adder,&quot; <i>arXiv:2612.07773</i>, 2026.'
publisherurl: "https://arxiv.org/abs/2612.07773"
pdfurl: "https://arxiv.org/pdf/2612.07773"
paperurl: "https://arxiv.org/pdf/2612.07773"
bibtex: |
  @misc{gulafshan2026ultralowlatencymemristivestatefuladder,
    title         = {Ultra-Low-Latency Memristive Stateful Adder},
    author        = {Gulafshan and Fabian Seiler and Nima TaheriNejad},
    year          = {2026},
    eprint        = {2612.07773},
    archivePrefix = {arXiv},
    primaryClass  = {cs.ET},
    url           = {https://arxiv.org/abs/2612.07773}
  }
---

**Authors:** Gulafshan, **F. Seiler**, N. TaheriNejad

**Venue:** arXiv:2612.07773 (preprint)

## Abstract

Stateful memristive logic enables computation directly within RRAM crossbar arrays, but architectural constraints limit computational efficiency. Reducing latency requires exploiting crossbar-level and algorithm-level parallelism, including reducing the number of logic operations. This work presents two low-latency stateful memristive ripple-carry adders that combine crossbar-level parallelism using novel minority- logic primitives. A generalized multi-output minority primitive generates identical outputs in a single operation, eliminating additional copy operations while increasing the operating-voltage margin. A weighted dual-output five-input minority primitive exploits distinguishable low-resistance states to compute the complemented carry of a two-bit adder in one operation. These primitives enable two (N)-bit adder architectures with latencies of (2N+3) and (N+4) steps, respectively, using (7N+1) memristors. The proposed adders achieve up to 91.7% and 94.1% lower latency for 8-bit and 64-bit addition, respectively, compared to the state-of-the-art memristive adders. Circuit-level LTspice simulations using a realistic model, MemSim+ which is fitted to experimentally measured electrochemical metallization memristor characteristics, validate the functionality of the proposed adders. Variation analyses show the effects of resistance-state and switching-threshold variations and demonstrate the potential of the proposed multi-output minority logic to improve the operating-voltage margin and, consequently, logic fidelity in the considered technology. These results establish a promising approach to reducing stateful memristive adder latency.

## Links

- [Publication page](https://arxiv.org/abs/2612.07773)
- [Paper (PDF)](https://arxiv.org/pdf/2612.07773)
