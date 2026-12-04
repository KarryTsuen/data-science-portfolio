# Data Science Portfolio

Portfolio site for **Zhi Quan Xie**, published with GitHub Pages.

**Live site:** https://karrytsuen.github.io/data-science-portfolio/

## What it shows

A single page with a short introduction, three case studies from the CISC7204 project, and a
description of how the work is done.

| Section | Content |
| --- | --- |
| Hero | Who I am and the question the project answers |
| Case study 01 | Coding 20,314 comments across six dimensions |
| Case study 02 | Validating the labels against a human gold standard |
| Case study 03 | The two course assignments behind the project |
| About | Background and technical skills |
| Process | Define → check → report |
| Contact | Links to the project archive and the GitHub profile |

## Project repository

<https://github.com/KarryTsuen/data-science-project>

The full course archive — datasets, codebook, notebooks, figures and the 47-page report — is at
<https://github.com/KarryTsuen/CISC7204-MC636838-2026GitHub/tree/main/cisc7204-Class_A-Team_02-FinalProjectArchive>

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: one static page, no build step |
| `assets/hero.png` | Sankey diagram of speaker types and stances |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `README.md` | This file |

## Publish it

1. Create a public repository named `data-science-portfolio`.
2. Upload `index.html`, `assets/` and `.nojekyll` to the repository root.
3. Open **Settings → Pages**, choose *Deploy from a branch*, branch `main`, folder `/ (root)`, then save.
4. The site appears at `https://<username>.github.io/data-science-portfolio/` within a minute.

## Run it locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Editing the page

Everything is in `index.html`. The text sits in ordinary HTML elements — headings, paragraphs
and list items — so a change is a change to that text. The colours and sizes are CSS variables
declared once at the top of the `<style>` block.

## Credits

Layout adapted from a public single-page portfolio template. No stock photography is used; the
hero image is a figure from this project.
