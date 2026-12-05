# Data Science Portfolio

Portfolio site for **XIE ZHIQUAN (MC636838)**, published with GitHub Pages for CISC7204.

**Live site:** https://karrytsuen.github.io/data-science-portfolio/

## Research question

What governance pain points and incidents do Guangzhou residents and riders describe in online
community posts, and how are they distributed across the city?

## What it shows

One static page telling the story of a single project: identifying governance pain points and
incidents of e-bikes from Xiaohongshu data for Guangzhou, China.

| Section | Content |
| --- | --- |
| Hero | Project title, my role, and the three action links |
| Why Guangzhou | Four reasons for the study area, with registration growth and field photographs |
| Data source | Xiaohongshu as the platform, the 18 hashtags, and the DeepSeek annotation pipeline |
| Accuracy validation | Agreement and macro-F1 for six dimensions, against 584 human-coded records |
| Skills | The methods actually used, by area |
| Visualization | Seven result figures, each with a one-line reading |
| Project status | What is completed, and the three items still open with a plan |
| Find the work | Links to the archive, the repository and the email |

## Main findings

- Competition with motor traffic is the most frequent pain point (16.8% of classifiable labels),
  followed by a lack of non-motorised infrastructure (15.9%).
- Impoundment or an official penalty dominates the event labels (55.1%).
- Mentioned locations concentrate inside the second ring; the core and near-central districts
  cover almost every category in the taxonomy.
- Stronger enforcement and oversight is the most common citizen suggestion (53.7%).

## Data and permissions

- Source: public posts and comments on Xiaohongshu, collected through a hashtag crawl at a search
  depth of 20 pages.
- Personal identifiers were not retained; only the post text and its coded labels are published.
- The coded dataset is released as part of the course archive for academic verification.

## Reproduce the figures

The figures on this page were produced by the notebooks in the course repository:

<https://github.com/KarryTsuen/CISC7204-MC636838-2026GitHub/tree/main/cisc7204-Class_A-Team_02-FinalProjectArchive>

1. Install the dependencies listed in that archive (`requirements.txt`).
2. Open `【3D】Visualization, description and assessment.ipynb`.
3. Run all cells; the figures are written to `【5】Visual diagrams`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site — one static page, no build step |
| `assets/` | Every figure used on the page (`【Figure 1】`…`【Figure 16】`, `Rednote.jpg`) |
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

## Limitations

- The corpus is a selected sample of one platform, not a random sample of road users, so a share
  of labels describes the discussion rather than the street.
- Inter-annotator agreement could not be computed: the three annotators coded disjoint samples.
- District counts are raw mentions rather than rates per population or road-network length.

## Credits

Layout written for this project. No stock photography is used; every image is a figure or a field
photograph from the project itself.
