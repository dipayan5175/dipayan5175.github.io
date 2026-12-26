# Dipayan Banik Academic Portfolio

Source for [dipayan5175.github.io](https://dipayan5175.github.io), built with [al-folio](https://github.com/alshedivat/al-folio) (Jekyll).

## Where to edit

| Content | File |
| --- | --- |
| Bio and interest tags | `_pages/about.md` |
| Role and affiliation | `_data/profile.yml` |
| News | `_data/news.yml` |
| Page layout and colors | `_layouts/site.liquid` (menu, styles, footer), one layout per page in `_layouts/` |
| Publications  | `_bibliography/papers.bib` |
| Experience, education, awards, service | `_data/cv.yml` |
| Downloadable CV | `documents/Academic_CV-Dipayan.pdf` |
| Profile links | `_data/socials.yml` |
| Photo | `assets/img/website.jpg` |
| Site settings | `_config.yml` |

Each publication needs `keywords` set to `conference`, `workshop` or `poster`.

## Preview locally

With Docker running:

```powershell
docker compose up
```

Then open http://localhost:8080.

## Deploying

A push to `main` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch.
GitHub Pages must be set to serve from `gh-pages` (Settings > Pages > Deploy from a branch).
