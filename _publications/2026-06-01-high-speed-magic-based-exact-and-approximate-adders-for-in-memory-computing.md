---
title: "High-Speed MAGIC-Based Exact and Approximate Adders for In-Memory Computing"
collection: publications
category: manuscripts
permalink: /publication/2026-06-01-high-speed-magic-based-exact-and-approximate-adders-for-in-memory-computing
excerpt: "Exact and approximate MAGIC-based adder architectures designed to accelerate arithmetic inside memristive memory."
date: 2026-06-01
venue: "IEEE Journal on Emerging and Selected Topics in Circuits and Systems (JETCAS)"
citation: "N. Kaushik, <strong>F. Seiler</strong>, N. Amirafshar, N. TaheriNejad, S. Bodapati. (2026). &quot;High-Speed MAGIC-Based Exact and Approximate Adders for In-Memory Computing.&quot; <i>IEEE Journal on Emerging and Selected Topics in Circuits and Systems, 16(2), 312–326</i>."
authors: "N. Kaushik, **F. Seiler**, N. Amirafshar, N. TaheriNejad, S. Bodapati"
doi: "10.1109/JETCAS.2026.3669637"
publisherurl: "https://doi.org/10.1109/JETCAS.2026.3669637"
pdfurl: "https://eclectx.org/Publications/J47.pdf"
paperurl: "https://eclectx.org/Publications/J47.pdf"
bibtex: |
  @ARTICLE{Kaushik2026,
    author={Kaushik, Nandit and Seiler, Fabian and Amirafshar, Nima and TaheriNejad, Nima and Bodapati, Srinivasu},
    journal={IEEE Journal on Emerging and Selected Topics in Circuits and Systems},
    title={High-Speed MAGIC-Based Exact and Approximate Adders for In-Memory Computing},
    year={2026},
    volume={16},
    number={2},
    pages={312-326},
    keywords={Adders;Memristors;Logic;Energy efficiency;Resistance;Machine learning;Costs;Accuracy;Parallel architectures;Approximate computing;Memristor;MAGIC;adders;approximate computing;IMPLY},
    doi={10.1109/JETCAS.2026.3669637}
  }
---

**Authors:** N. Kaushik, **F. Seiler**, N. Amirafshar, N. TaheriNejad, S. Bodapati

**Venue:** IEEE Journal on Emerging and Selected Topics in Circuits and Systems (JETCAS)

## Abstract

As silicon scaling nears its limits and the Big Data era unfolds, in-memory computing is increasingly important for overcoming the Von Neumann bottleneck and thus enhancing modern computing performance. One of the rising in-memory technologies are Memristors, which are resistors capable of memorizing state based on an applied voltage, making them useful for storage and computation. Another emerging computing paradigm is Approximate Computing, which allows for errors in calculations to in turn reduce die area, processing time and energy consumption. In an attempt to combine both concepts and leverage their benefits, we propose the memristor-based adaptive approximate adder ApprOchs - which is able to selectively compute segments of an addition either approximately or exactly. ApprOchs is designed to adapt to the input data given and thus only compute as much as is needed, a quality current State-of-the-Art (SoA) in-memory adders lack. Despite also using OR-based approximation in the lower k bit, ApprOchs has the edge over S-SINC [42] because ApprOchs can skip the computation of the upper n-k bit for a small number of possible input combinations (22k of 22n possible combinations skip the upper bits). Compared to SoA in-memory approximate adders, ApprOchs outperforms them in terms of energy consumption while being highly competitive in terms of error behavior, with moderate speed and area efficiency. In application use cases, ApprOchs demonstrates its energy efficiency, particularly in machine learning applications. In MNIST classification using Deep Convolutional Neural Networks, we achieve 78.4% energy savings compared to SoA approximate adders with the same accuracy as exact adders at 98.9%, while for k-means clustering, we observed a 69% reduction in energy consumption with no quality drop in clustering results compared to the exact computation. For image blurring, we achieve up to 32.7% energy reduction over the exact computation and in its most promising configuration (k = 3), the ApprOchs adder consumes 13.4% less energy than the most energy-efficient competing SoA design (S-SINC+), while achieving a similarly excellent median image quality at 43.74dB PSNR and 0.995 SSIM.

## Links

- [Publication page](https://doi.org/10.1109/JETCAS.2026.3669637)
