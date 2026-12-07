---
title: "{{ replace .File.ContentBaseName "-" " " | title }}"
date: {{ .Date }}
authors: ["Jon Irureta"]
venue: "arXiv preprint"
venue_short: "arXiv"
status: "preprint"  # or "journal" / "conference"
selected: true      # show on the homepage
description: ""     # <155 chars, for search engines
tldr: ""            # one or two sentences shown on the card; markdown allowed
teaser: "teaser.png"
teaser_caption: ""
pdf: ""
links:
  - name: arXiv
    url: ""
  - name: Code
    url: ""
bibtex: |
  @misc{key,
  }
---

Abstract goes here.
