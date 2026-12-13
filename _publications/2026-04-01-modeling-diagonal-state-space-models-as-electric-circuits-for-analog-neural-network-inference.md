---
title: "Modeling Diagonal State Space Models as Electric Circuits for Analog Neural Network Inference"
collection: publications
category: conferences
permalink: /publication/2026-04-01-modeling-diagonal-state-space-models-as-electric-circuits-for-analog-neural-network-inference
excerpt: "An analog circuit mapping of diagonal state-space models for neural-network inference, evaluated through circuit simulation."
date: 2026-04-01
venue: "ECML PKDD 2025 Workshops (Springer proceedings)"
citation: "M. Bittner, D. Schnöll, <strong>F. Seiler</strong>, M. Wess, A. Jantsch. (2026). &quot;Modeling Diagonal State Space Models as Electric Circuits for Analog Neural Network Inference.&quot; <i>ECML PKDD 2025 Workshops (Springer proceedings, published 2026), pp. 416–431</i>."
authors: "M. Bittner, D. Schnöll, **F. Seiler**, M. Wess, A. Jantsch"
doi: "10.1007/978-3-032-19099-4_30"
publisherurl: "https://doi.org/10.1007/978-3-032-19099-4_30"
pdfurl: "https://jantsch.se/AxelJantsch/papers/2025/MatthiasBittner-AnalogSSM.pdf"
paperurl: "https://jantsch.se/AxelJantsch/papers/2025/MatthiasBittner-AnalogSSM.pdf"
bibtex: |
  @inproceedings{Bittner2026DiagonalSSM,
    author    = {Bittner, Matthias and Schn{\"o}ll, Daniel and Seiler, Fabian and Wess, Matthias and Jantsch, Axel},
    title     = {Modeling Diagonal State Space Models as Electric Circuits for Analog Neural Network Inference},
    booktitle = {Machine Learning and Principles and Practice of Knowledge Discovery in Databases: ECML PKDD 2025 International Workshops, Revised Selected Papers, Part II},
    pages     = {416--431},
    publisher = {Springer},
    year      = {2026},
    doi       = {10.1007/978-3-032-19099-4_30}
  }
---

**Authors:** M. Bittner, D. Schnöll, **F. Seiler**, M. Wess, A. Jantsch

**Venue:** Machine Learning and Principles and Practice of Knowledge Discovery in Databases: International Workshops of ECML PKDD 2025 

## Abstract

Neural networks based on State Space Models (SSMs) have shown good performance on long sequence modeling tasks, such as raw audio classification. So far, their continuous-time parameter representation has not been used for analog neural network computing. We propose AnalogSSM, a diagonal and real-valued SSM architecture that can be converted into a purely analog electric circuit representation consisting of adder/subtraction, low-pass, and rectifier operational amplifier circuits. Targeting hotword detection based on the Google Speech Commands dataset, we evaluate three model configurations ranging from 0.15k–1.3k parameters. Achieving, on average, over ten individual hotwords, an accuracy range of 84.5%–90.8% with discrete models in PyTorch. The synthesized electric circuits are simulated and evaluated with LTspice. On average, we observe accuracy drops of 2.9pp with the continuous-time analog circuits only consisting of 70–238 operational amplifiers.

## Links

- [Publication page](https://doi.org/10.1007/978-3-032-19099-4_30)
- [Paper (PDF)](https://jantsch.se/AxelJantsch/papers/2025/MatthiasBittner-AnalogSSM.pdf)
- [TU Wien repository](https://repositum.tuwien.at/handle/20.500.12708/229276)
