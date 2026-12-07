---
title: "Know the Design, Pick the Attack: Sentence-Keyed Watermarks for LLMs"
date: 2026-11-25
authors: ["Jon Carmona", "Jon Irureta", "Jon Imaz", "Aizea Lojo", "Juan Martínez-Romo", "Lourdes Araujo"]
venue: "arXiv preprint"
venue_short: "arXiv"
status: "preprint"
selected: false
description: "KeyedLex: an LLM watermark keyed on the grammar of the previous sentence, resisting attackers who use a published watermark design to choose between erasing and forging."
tldr: "An attacker who knows a watermark's published design can choose to erase or forge it. **KeyedLex** reads its key from the previous sentence's grammar and holds up better than existing LLM watermarks."
teaser: "teaser.png"
teaser_caption: "KeyedLex balances resistance to forgery and to paraphrase."
pdf: "https://arxiv.org/pdf/2611.34505"
links:
  - name: arXiv
    url: "https://arxiv.org/abs/2611.34505"
  - name: PDF
    url: "https://arxiv.org/pdf/2611.34505"
bibtex: |
  @misc{carmona2026knowdesignpickattack,
    title         = {Know the Design, Pick the Attack: Sentence-Keyed Watermarks for LLMs},
    author        = {Jon Carmona and Jon Irureta and Jon Imaz and Aizea Lojo and Juan Mart{\'i}nez-Romo and Lourdes Araujo},
    year          = {2026},
    eprint        = {2611.34505},
    archivePrefix = {arXiv},
    primaryClass  = {cs.CL},
    url           = {https://arxiv.org/abs/2611.34505}
  }
---

A watermark lets the provider of a language model recognise the text its model wrote, which matters more as generated text becomes hard to tell from human writing: provenance underpins academic integrity, the fight against misinformation and new regulation. Providers have started to watermark the text of their models, and to explain how their watermarks work. Explaining a watermark, however, also tells an attacker how to break it, and there are two ways to do so: reword the text to erase the mark, or learn the mark and copy it onto text the model never wrote. Each attack has been studied on its own. We study an attacker that reads the published design to choose between them: it erases the watermarks that are hard to learn and forges the ones that survive rewording. Against it, every existing watermark we compare fails. We propose KeyedLex, which reads its secret key from the grammar of the previous sentence, which rewording changes little, and whose detector does not need to recover the key exactly. It outperforms every watermark we compare on both models we test, losing about half of its signal where the best alternative loses two thirds, at no extra cost in text quality over the best-known watermarks.
