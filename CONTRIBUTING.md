# Contributing & Peer Review Guidelines — PhotonArxiv

Thank you for contributing to **PhotonArxiv**. Every submission is openly reviewed for physical/numerical clarity, open licensing, and reproducibility before being merged, published on our `github.io` HTML/PDF reader, and archived with a Zenodo DOI.

## 1. Scope & Submission Standards

Submissions should focus on FDTD, computational electromagnetics (CEM), or nanophotonics and include:
- **Simulation Parameters:** Spatial resolution ($\Delta x, \Delta y, \Delta z$ or points per wavelength), Courant factor, boundary conditions (PML thickness, Bloch/periodic boundaries), source type/bandwidth, and material refractive index models ($n, k$ or Drude-Lorentz parameters).
- **Explicit Open License:** `CC-BY-4.0` or `CC0-1.0` for papers/datasets, and `MIT`, `Apache-2.0`, or `GPL-3.0` for simulation scripts.
- **Runnable Code, Data, or Paper PDF:** Include open-source solver scripts (Meep, openEMS, S4, Python FDTD), structured data exports (`.csv`, `.h5`, `.npz`), and an optional `paper.pdf` for direct browser viewing.

## 2. Step-by-Step Submission Workflow

### Step 1: Open a Submission Intake Issue
Go to **Issues > New Issue** and select **PhotonArxiv Submission Intake**. Provide your title, authors, ORCID iDs, solver/method details, abstract, license, and proposed folder slug (`YYYY-short-slug`).

### Step 2: Prepare Your Submission Folder
Fork `photonarxiv` and create a folder under `submissions/<year>-<slug>/` following `submissions/2026-si-waveguide-mode-fdtd/`:

```text
submissions/2026-your-slug/
├── README.md          # Title, authors, ORCIDs, simulation setup, and reproduction steps
├── metadata.yml       # Structured metadata validated automatically by CI & used to build github.io
├── LICENSE            # Open license for your submission
├── paper.pdf          # (Optional) Preprint or technical note PDF rendered in the HTML reader
├── data/              # Simulation outputs, spectra, field slices, or material tables
└── code/              # Simulation scripts, geometry builders, and analysis/plotting code
```

### Step 3: Open a Pull Request
Open a Pull Request against `main` referencing your intake issue (`Closes #<issue-number>`). GitHub Actions automatically validates your folder and `metadata.yml`.

## 3. Open Peer Review & Acceptance

Community reviewers evaluate numerical soundness, reproducibility, and citations via the **Community Peer Review** issue form or directly on the `github.io` paper reader page. Once approved and merged into `main`:
1. GitHub Actions automatically rebuilds the `github.io` catalog, generates an HTML reader page for your submission, and updates `manuscripts.json`.
2. Maintainers tag a GitHub Release (`vX.Y.Z`) so Zenodo mints a permanent DataCite DOI.
