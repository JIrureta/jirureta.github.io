---
title: "Grow, Assess, Compress: Adaptive Backbone Scaling for Memory-Efficient Class Incremental Learning"
date: 2026-03-09
authors: ["Adrian Garcia-Castañeda", "Jon Irureta", "Jon Imaz", "Aizea Lojo"]
venue: "arXiv preprint"
venue_short: "arXiv"
status: "preprint"
selected: true
description: "GRACE: a grow–assess–compress cycle for class-incremental learning that reduces memory by up to 73% versus purely expansion-based models."
tldr: "Rather than adding a backbone per task, GRACE measures how saturated the model's capacity is and then **grows or compresses**: state-of-the-art class-incremental accuracy with up to **73% less memory**."
teaser: "teaser.png"
teaser_caption: "The cyclic GRow, Assess, ComprEss (GRACE) framework."
pdf: "https://arxiv.org/pdf/2603.08426"
links:
  - name: arXiv
    url: "https://arxiv.org/abs/2603.08426"
  - name: PDF
    url: "https://arxiv.org/pdf/2603.08426"
  - name: Code
    url: "https://github.com/ai-digilab/GRACE"
bibtex: |
  @misc{garciacastaneda2026grace,
    title         = {Grow, Assess, Compress: Adaptive Backbone Scaling for Memory-Efficient Class Incremental Learning},
    author        = {Adrian Garcia-Casta{\~n}eda and Jon Irureta and Jon Imaz and Aizea Lojo},
    year          = {2026},
    eprint        = {2603.08426},
    archivePrefix = {arXiv},
    primaryClass  = {cs.LG},
    url           = {https://arxiv.org/abs/2603.08426}
  }
---

Class Incremental Learning (CIL) poses a fundamental challenge: maintaining a balance between the plasticity required to learn new tasks and the stability needed to prevent catastrophic forgetting. While expansion-based methods effectively mitigate forgetting by adding task-specific parameters, they suffer from uncontrolled architectural growth and memory overhead. In this paper, we propose a novel dynamic scaling framework that adaptively manages model capacity through a cyclic "GRow, Assess, ComprEss" (GRACE) strategy. Crucially, we supplement backbone expansion with a novel saturation assessment phase that evaluates the utilization of the model's capacity. This assessment allows the framework to make informed decisions to either expand the architecture or compress the backbones into a streamlined representation, preventing parameter explosion. Experimental results demonstrate that our approach achieves state-of-the-art performance across multiple CIL benchmarks, while reducing memory footprint by up to a 73% compared to purely expansionist models.
