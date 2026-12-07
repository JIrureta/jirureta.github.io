---
title: "DPMA: Learning to Compress Mixture-of-Experts Models"
date: 2026-11-20
authors: ["Jon Irureta", "Jon Imaz", "Philipp Wiesner", "Gorka Azkune", "Javier Fernandez-Marques", "Alex Iacob", "Andrej Jovanović", "Aizea Lojo", "Nicholas D. Lane"]
venue: "arXiv preprint"
venue_short: "arXiv"
status: "preprint"
selected: true
description: "DPMA learns, by gradient descent, how to compress each layer of a Mixture-of-Experts model under a global expert budget, without retraining the model."
tldr: "Gradient descent decides **how and where** to shrink an MoE model's experts under a global budget, with frozen weights and no retraining. Best average accuracy across four MoE models, and up to **+6.7 points** at 75% expert reduction."
teaser: "teaser.png"
teaser_caption: "Typical methods keep the same number of experts in every layer; DPMA learns per-layer compression operations and how to allocate a fixed total expert budget across layers."
pdf: "https://arxiv.org/pdf/2611.27759"
links:
  - name: arXiv
    url: "https://arxiv.org/abs/2611.27759"
  - name: PDF
    url: "https://arxiv.org/pdf/2611.27759"
bibtex: |
  @misc{irureta2026dpmalearningcompressmixtureofexperts,
    title         = {DPMA: Learning to Compress Mixture-of-Experts Models},
    author        = {Jon Irureta and Jon Imaz and Philipp Wiesner and Gorka Azkune and Javier Fernandez-Marques and Alex Iacob and Andrej Jovanovi{\'c} and Aizea Lojo and Nicholas D. Lane},
    year          = {2026},
    eprint        = {2611.27759},
    archivePrefix = {arXiv},
    primaryClass  = {cs.LG},
    url           = {https://arxiv.org/abs/2611.27759}
  }
---

Mixture-of-Experts (MoE) architectures offer high computational efficiency, but storing all experts requires substantial memory and limits deployment on resource-constrained hardware. Most retraining-free MoE compression methods commit to either pruning or merging experts, often with a uniform compression ratio across layers. We introduce DPMA (Differentiable Prune Merge Absorb), which jointly learns compression operations and layer-wise expert allocation through gradient descent under a global expert budget. Separate learnable coefficients allow DPMA to prune experts, merge their parameters, and absorb their routing contributions by forwarding routing weights to retained experts. These coefficients and expert assignments are optimised to match the original model's outputs on calibration data while its weights remain frozen. Across four MoE models, eight multiple-choice benchmarks, and five compression ratios, DPMA achieves the highest accuracy averaged over benchmarks and compression ratios on each model among the evaluated methods. At 75% expert reduction, it outperforms the strongest baseline on every model, with gains of up to 6.7 percentage points.
