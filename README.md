# jirureta.github.io

Source for [jirureta.github.io](https://jirureta.github.io), built with [Hugo](https://gohugo.io) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme, starting from [pmichaillat/hugo-website](https://github.com/pmichaillat/hugo-website). Pushing to `main` deploys via GitHub Actions (`.github/workflows/hugo.yml`).

## Editing

| What | Where |
| --- | --- |
| Bio | `content/_index.md` |
| Name, role, affiliations, photo, social links | `config.yml` (`params.home`, `params.socialIcons`) |
| News | `data/news.yaml` (newest first) |
| Publications | `content/publications/<slug>/index.md` + `teaser.png` |
| CV | `static/CV.pdf` |
| Styling | `assets/css/extended/custom.css` |

Add a paper with `hugo new publications/<slug>/index.md`, then drop a `teaser.png` in that folder. Set `selected: true` to show it on the homepage.

## Local preview

```bash
hugo server
```

Requires Hugo extended ≥ 0.147.2.
