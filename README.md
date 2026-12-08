# PhotonArxiv

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

**PhotonArxiv** is a zero-cost, community-operated open-science repository for **FDTD, numerical electromagnetics, and nanophotonics** research artifacts—powered by **GitHub**, **Zenodo**, **GitHub Pages**, and **ORCID**.

> *Note: PhotonArxiv is an independent, community-curated simulation and reproducible artifact repository and is not affiliated with arXiv.org.*

## Key Features

- **Automated `github.io` Catalog & HTML/PDF Paper Reader:** Every push or merged Pull Request to `main` automatically scans `submissions/`, copies any attached `paper.pdf`, generates an arXiv-style HTML paper reader page (with embedded PDF viewer, BibTeX citation, Zenodo DOI link, and Giscus peer-review comments), and deploys to GitHub Pages (`https://haimabati-dey.github.io/photonarxiv/`).
- **Personal Homepage "Working Manuscript" Integration:** Includes a standalone `templates/working_manuscript_embed.html` snippet and auto-generated `manuscripts.json` feed so you can display live Working Manuscripts under a new **Working Manuscript** tab on `https://haimabati-dey.github.io/publications.html`.
- **Open Submission & Peer Review:** Contributors submit via GitHub Issues and Pull Requests; community members review openly on GitHub or directly below each paper on the `github.io` reader page.
- **Permanent Archiving & DOIs:** Tagged GitHub releases are automatically archived on Zenodo with persistent DataCite DOIs under the **PhotonArxiv** Zenodo Community.

## Repository Structure

```text
photonarxiv/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── submission.yml                  # Structured intake for FDTD / nanophotonics submissions
│   │   └── peer_review.yml                 # Structured peer-review checklist for community reviewers
│   └── workflows/
│       ├── validate_submission.yml         # Automated CI checks on pull requests
│       └── build_pages.yml                 # Auto-builds & deploys HTML catalog + JSON feed to github.io
├── scripts/
│   └── build_catalog.py                    # Static site generator turning submissions/ into HTML + PDF + JSON
├── templates/
│   ├── paper_reader.html                   # HTML paper reader template (PDF embed, BibTeX, Giscus reviews)
│   └── working_manuscript_embed.html       # Ready-to-paste HTML tab & dynamic list for publications.html
├── submissions/
│   └── 2026-si-waveguide-mode-fdtd/        # Reference FDTD simulation submission
├── CITATION.cff                            # Machine-readable repository citation metadata
├── CODE_OF_CONDUCT.md                      # Community standards and moderation policy
├── CONTRIBUTING.md                         # Submission rules, review workflow, and acceptance criteria
├── LICENSE                                 # CC-BY-4.0 default repository license
└── README.md                               # Repository overview and setup instructions
```

## One-Time Setup Checklist

1. **Upload files to `photonarxiv`:** Push all files (including `.github/`) to `https://github.com/haimabati-dey/photonarxiv`.
2. **Enable Automated GitHub Pages:** In `photonarxiv` **Settings > Pages**, set **Build and deployment > Source** to **GitHub Actions**, and save. Your site will auto-build at `https://haimabati-dey.github.io/photonarxiv/`.
3. **Add "Working Manuscript" Tab to Your Homepage (`publications.html`):** Open `templates/working_manuscript_embed.html` and paste its tab button and section into `https://haimabati-dey.github.io/publications.html` (in your `haimabati-dey.github.io` repo). It automatically fetches live manuscripts from `https://haimabati-dey.github.io/photonarxiv/manuscripts.json`.
4. **Enable Discussions & Giscus Reviews (Optional):** In `photonarxiv` **Settings > General > Features**, check **Discussions**. Configure [giscus.app](https://giscus.app/) and paste your repo/category IDs into `templates/paper_reader.html`.
5. **Connect Zenodo:** Sign in at [zenodo.org](https://zenodo.org/) with GitHub, toggle `photonarxiv` **ON** under **GitHub** settings, create the **PhotonArxiv** community, and publish release `v0.1.0` to mint your first DOI.
