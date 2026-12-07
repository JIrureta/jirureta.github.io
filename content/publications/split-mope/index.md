---
title: "Mixture of Predefined Experts: Maximizing Data Usage on Vertical Federated Learning"
date: 2026-02-13
authors: ["Jon Irureta", "Gorka Azkune", "Jon Imaz", "Aizea Lojo", "Javier Fernandez-Marques"]
venue: "arXiv preprint"
venue_short: "arXiv"
status: "preprint"
selected: true
description: "Split-MoPE: a mixture of predefined experts that uses every partially aligned sample in vertical federated learning, in a single communication round."
tldr: "One predefined expert per data-alignment pattern lets **every partially aligned sample** contribute. Single-round training, robust to noisy or malicious participants, and interpretable per-sample contributions."
teaser: "teaser.png"
teaser_caption: "Split-MoPE combines split learning with a classification head built from a Mixture of Predefined Experts."
pdf: "https://arxiv.org/pdf/2602.12708"
links:
  - name: arXiv
    url: "https://arxiv.org/abs/2602.12708"
  - name: PDF
    url: "https://arxiv.org/pdf/2602.12708"
  - name: Code
    url: "https://github.com/ai-digilab/Split-MoPE"
bibtex: |
  @misc{irureta2026mixturepredefinedexpertsmaximizing,
    title         = {Mixture of Predefined Experts: Maximizing Data Usage on Vertical Federated Learning},
    author        = {Jon Irureta and Gorka Azkune and Jon Imaz and Aizea Lojo and Javier Fernandez-Marques},
    year          = {2026},
    eprint        = {2602.12708},
    archivePrefix = {arXiv},
    primaryClass  = {cs.LG},
    url           = {https://arxiv.org/abs/2602.12708}
  }
---

Vertical Federated Learning (VFL) has emerged as a critical paradigm for collaborative model training in privacy-sensitive domains such as finance and healthcare. However, most existing VFL frameworks rely on the idealized assumption of full sample alignment across participants, a premise that rarely holds in real-world scenarios. To bridge this gap, this work introduces Split-MoPE, a novel framework that integrates Split Learning with a specialized Mixture of Predefined Experts (MoPE) architecture. Unlike standard Mixture of Experts (MoE), where routing is learned dynamically, MoPE uses predefined experts to process specific data alignments, effectively maximizing data usage during both training and inference without requiring full sample overlap. By leveraging pretrained encoders for target data domains, Split-MoPE achieves state-of-the-art performance in a single communication round, significantly reducing the communication footprint compared to multi-round end-to-end training. Furthermore, unlike existing proposals that address sample misalignment, this novel architecture provides inherent robustness against malicious or noisy participants and offers per-sample interpretability by quantifying each collaborator's contribution to each prediction. Extensive evaluations on vision (CIFAR-10/100) and tabular (Breast Cancer Wisconsin) datasets demonstrate that Split-MoPE consistently outperforms state-of-the-art systems such as LASER and Vertical SplitNN, particularly in challenging scenarios with high data missingness.
