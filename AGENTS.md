# Repository Guide (`brms-ws`)

## Overview

Teaching materials and reproducible R/Stan container setup for **Bayesian mixed-effects modeling (`brms`)** and **`lme4` model criticism** in linguistics, developed for the CRC 1252 Research Data and Methods Workshop Series at the University of Cologne.

- **Rendered tutorials (GitHub Pages):** `https://jobschepens.github.io/brms-ws/`
- **Primary container image (GHCR):** `ghcr.io/jobschepens/brms-workshop:working` (based on `rocker/verse:4.6.1`, Ubuntu Noble, with pre-compiled `CmdStan` at `/opt/cmdstan` and Posit Package Manager binaries pinned in `install.R`)

## Key Files and Directories

- `Dockerfile`, `install.R`, `.dockerignore` — Container definition, pinned R packages, and CmdStan setup (`/opt/cmdstan` + `CMDSTAN` env var for Apptainer/HPC compatibility).
- `docker-compose.yml` — Default local RStudio Server setup (`127.0.0.1:8787`, mounts `./materials` and `./results`).
- `docker-compose.projects.yml` — Optional committed Compose overlay for sibling research repositories (`../vicom-4lang`, `../temp/katja`, `../samplesize`, `../cont`). Keep machine-only overrides in gitignored `docker-compose.override.yml`.
- `binder/Dockerfile` — MyBinder image extending the pre-built GHCR image with `jupyter-rsession-proxy` (`?urlpath=rstudio`). Do not add a second `.binder/` directory.
- `.devcontainer/devcontainer.json` — VS Code Dev Container / GitHub Codespaces configuration using the pre-built GHCR image.
- `docker/dotfiles/` — Container `zshrc` and `aliases`.
- `materials/scripts/` — Quarto (`*.qmd`), R (`*.R`), and pre-rendered HTML/PDF tutorials for `brms` Modules 1–8.
- `materials/lme4/` — Quarto source for the `lme4` model criticism tutorial (rendered in CI into GitHub Pages under `/lme4/`).
- `materials/example-notebook/` — Starter R Markdown notebook (`example_01_basics.Rmd`).
- `ramses/` — Apptainer and SLURM scripts for running the container on the University of Cologne RAMSES HPC cluster.
- `prompts/AI_TRANSPARENCY.md` — AI assistance disclosure log (HIFIS / University of Cologne KI-Richtlinie §9.2).

## CI/CD Workflows

- `.github/workflows/docker-build.yml` — Builds and pushes `ghcr.io/jobschepens/brms-workshop` (`:working`, `:main`, `:main-<sha>`) and verifies every package in `install.R` plus `cmdstanr::cmdstan_path()` via `.github/scripts/verify-packages.R`.
- `.github/workflows/render-quarto.yml` — Renders `materials/lme4/session29-lme4-model-criticism.qmd` inside the GHCR container and deploys `materials/scripts` + `lme4/` to GitHub Pages.
- `.github/workflows/mirror-gitlab.yml` — Mirrors branches and tags to `gitlab.git.nrw`.
- `.gitlab-ci.yml` — Syncs the verified GHCR image to `registry.git.nrw` with Skopeo and publishes GitLab Pages.

## Conventions

- Keep `install.R` package declarations as literal strings in `install.packages(...)` calls so `.github/scripts/verify-packages.R` can parse and verify them automatically.
- Keep `docker-compose.yml` portable (no machine-specific parent paths) and never commit `.env` or `docker-compose.override.yml`.
- Use plain, accessible English in user-facing documentation.
