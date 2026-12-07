---
title: "Towards Active Participant Centric Vertical Federated Learning: Some Representations May Be All You Need"
date: 2026-01-14
authors: ["Jon Irureta", "Jon Imaz", "Aizea Lojo", "Javier Fernandez-Marques", "Iñigo Perona", "Marco González"]
venue: "Knowledge-Based Systems"
venue_short: "KBS"
status: "journal"
selected: true
description: "APC-VFL: vertical federated learning with partially aligned data and a single communication step. Published in Knowledge-Based Systems, 2026."
tldr: "Each party learns label-free representations of its own data; the label-holding party then distils them in **a single communication step**, making vertical FL work when only a fraction of samples are shared — at a fraction of the communication cost."
teaser: "teaser.png"
teaser_caption: "The APC-VFL pipeline: local unsupervised representation learning at each participant, aligned representation learning, and knowledge distillation at the active participant."
doi: "10.1016/j.knosys.2026.115334"
pdf: "https://arxiv.org/pdf/2410.17648"
links:
  - name: Paper
    url: "https://doi.org/10.1016/j.knosys.2026.115334"
  - name: arXiv
    url: "https://arxiv.org/abs/2410.17648"
bibtex: |
  @article{irureta2026apcvfl,
    title   = {Towards Active Participant Centric Vertical Federated Learning: Some Representations May Be All You Need},
    author  = {Irureta, Jon and Imaz, Jon and Lojo, Aizea and Fernandez-Marques, Javier and Perona, I{\~n}igo and Gonz{\'a}lez, Marco},
    journal = {Knowledge-Based Systems},
    volume  = {336},
    pages   = {115334},
    year    = {2026},
    doi     = {10.1016/j.knosys.2026.115334}
  }
---

Existing Vertical FL (VFL) methods often struggle with realistic and unaligned data partitions, and incur into high communication costs and significant operational complexity. This work introduces a novel approach to VFL, Active Participant Centric VFL (APC-VFL), that excels in scenarios when data samples among participants are partially aligned at training. Among its strengths, APC-VFL only requires a single communication step with the active participant. This is made possible through a local and unsupervised representation learning stage at each participant followed by a knowledge distillation step in the active participant. Compared to other VFL methods such as SplitNN or VFedTrans, APC-VFL consistently outperforms them across three popular VFL datasets in terms of F1, accuracy and communication costs as the ratio of aligned data is reduced.
