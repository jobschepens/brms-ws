# BRMS Workshop: Bayesian Mixed-Effects Models for Linguists

[![Docker Image Build](https://github.com/jobschepens/brms-ws/actions/workflows/docker-build.yml/badge.svg)](https://github.com/jobschepens/brms-ws/actions/workflows/docker-build.yml)
[![Launch Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/jobschepens/brms-ws/main?urlpath=rstudio)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/jobschepens/brms-ws)
[![License: MIT](https://img.shields.io/badge/License-MIT-005176.svg)](./LICENSE)
[![AI assistance: moderate](https://img.shields.io/badge/AI_assistance-moderate-8a5a00)](./prompts/AI_TRANSPARENCY.md)

Hands-on tutorials and a ready-to-run R/Stan environment for **Bayesian mixed-effects modeling (`brms`)** and **`lme4` model criticism** in linguistics, built for the [CRC 1252 Research Data and Methods Workshop Series](https://sfb1252.github.io/talks/workshops/) at the University of Cologne.

You do not need to install Stan or R just to read the lessons — start with the rendered HTML pages below, or launch the pre-built environment in your browser or with Docker.

---

## Read the Tutorials Online (No Setup Needed)

Every module is rendered to HTML so you can read the code, plots, and explanations straight in your browser. See the [Curriculum Overview](./materials/scripts/README.md) for study designs and recommended books.

### Bayesian Mixed-Effects Modeling (`brms`)

| Module | Topic | Rendered HTML | CRC 1252 Session |
| --- | --- | --- | --- |
| **1** | Setting Priors | [Reaction times](https://jobschepens.github.io/brms-ws/01_setting_priors.html) · [Grammaticality](https://jobschepens.github.io/brms-ws/01_setting_priors_gram.html) | [Workshop 11](https://sfb1252.github.io/talks/workshops/11-bayesian-regression-models/) |
| **2** | Prior Predictive Checks | [Reaction times](https://jobschepens.github.io/brms-ws/02_prior_predictive_checks_rt.html) · [Grammaticality](https://jobschepens.github.io/brms-ws/02_prior_predictive_checks_gram.html) | [Workshop 11](https://sfb1252.github.io/talks/workshops/11-bayesian-regression-models/) |
| **3** | Posterior Predictive Checks | [Reaction times](https://jobschepens.github.io/brms-ws/03_posterior_predictive_checks_rt.html) · [Grammaticality](https://jobschepens.github.io/brms-ws/03_posterior_predictive_checks_gram.html) | [Workshop 11](https://sfb1252.github.io/talks/workshops/11-bayesian-regression-models/) |
| **4** | Comparing Priors (Sensitivity Analysis) | [Reaction times](https://jobschepens.github.io/brms-ws/04_comparing_priors_rt.html) | [Workshop 11](https://sfb1252.github.io/talks/workshops/11-bayesian-regression-models/) |
| **5** | Model Comparison with LOO Cross-Validation | [`05_loo.html`](https://jobschepens.github.io/brms-ws/05_loo.html) | [Workshop 13](https://sfb1252.github.io/talks/workshops/13-bayesian-model-comparison-cv/) |
| **6** | Practical Significance (ROPE, `emmeans`, `marginaleffects`) | [`06_rope.html`](https://jobschepens.github.io/brms-ws/06_rope.html) · [Sequential testing](https://jobschepens.github.io/brms-ws/06_sequential_testing.html) · [Continuous](https://jobschepens.github.io/brms-ws/06_sequential_testing_cont.html) | [Workshop 14](https://sfb1252.github.io/talks/workshops/14-bayesian-rope-testing/) · [Workshop 15](https://sfb1252.github.io/talks/workshops/15-bayes-factor/) |
| **7** | Bayes Factors and Hypothesis Testing | [`07_bayes_factors.html`](https://jobschepens.github.io/brms-ws/07_bayes_factors.html) | [Workshop 15](https://sfb1252.github.io/talks/workshops/15-bayes-factor/) |
| **8** | MCMC Convergence Diagnostics *(in progress)* | [`08_convergence.html`](https://jobschepens.github.io/brms-ws/08_convergence.html) | — |

### Mixed-Effects Model Criticism (`lme4`)

- **[lme4 Model Criticism & Mixed-Effects Diagnostics](https://jobschepens.github.io/brms-ws/lme4/session29-lme4-model-criticism.html)** — Companion tutorial for [CRC 1252 Workshop 27](https://sfb1252.github.io/talks/workshops/27-lme4-model-criticism/).

### Starter Notebook

- `materials/example-notebook/example_01_basics.Rmd` — Short introductory notebook covering data preparation, linear regression, posterior plots, and predictions.

---

## Run the Code Interactively

All four options use the same pre-built container (`ghcr.io/jobschepens/brms-workshop:working`) with R, RStudio Server, `brms`, and `CmdStan` already installed:

| Option | Best for | What you need | Typical start time |
| --- | --- | --- | --- |
| **[Binder](https://mybinder.org/v2/gh/jobschepens/brms-ws/main?urlpath=rstudio)** | Quick trial in a browser, nothing to install | Browser only (free, temporary session) | ~2–3 min |
| **[GitHub Codespaces](https://codespaces.new/jobschepens/brms-ws)** | Persistent cloud workspace in VS Code | Free GitHub account (60 hrs/month) | ~1–2 min |
| **Docker Compose** *(recommended locally)* | Fast, offline local work in RStudio Server | Docker Desktop (~15 GB disk, 8+ GB RAM) | Instant after first pull |
| **VS Code Dev Containers** | Local work directly inside VS Code | Docker Desktop + Dev Containers extension | Instant after first pull |

### Run Locally with Docker Compose (Recommended)

```bash
git clone https://github.com/jobschepens/brms-ws.git
cd brms-ws
docker compose pull
docker compose up -d
```

Open **`http://localhost:8787`** in your browser and sign in with username **`rstudio`** and password **`workshop`**. When finished, stop the container with `docker compose down`.

> **Tip:** The first Stan model you fit in a session takes ~30–60 seconds to compile; subsequent fits are much faster.

<details>
<summary>Alternative: run the container directly with <code>docker run</code></summary>

```bash
docker pull ghcr.io/jobschepens/brms-workshop:working
docker run -d -p 127.0.0.1:8787:8787 \
  -e PASSWORD=workshop \
  --shm-size=2g \
  -v "$(pwd)/materials:/home/rstudio/workshop/materials" \
  -v "$(pwd)/results:/home/rstudio/workshop/results" \
  ghcr.io/jobschepens/brms-workshop:working
```

</details>

- For detailed container options, see [README-docker.md](./README-docker.md).
- For running the container with Apptainer and SLURM on the University of Cologne RAMSES HPC cluster, see [ramses/README-ramses.md](./ramses/README-ramses.md).
- If you hit anonymous download limits on GitHub Container Registry, see [README-ghcr.md](./README-ghcr.md).
- An older mirror also exists on [Docker Hub](https://hub.docker.com/r/jobschepens/brms-workshop); prefer `ghcr.io/jobschepens/brms-workshop:working` for the current R 4.6.1 build.

### Run in Binder or VS Code Dev Containers

- **Binder:** Click the **Launch Binder** badge above (`binder/Dockerfile` builds directly on the pre-built GHCR image and proxies RStudio via `jupyter-rsession-proxy`). Open `materials/example-notebook/example_01_basics.Rmd` to test your setup.
- **VS Code Dev Containers:** Open this cloned folder in VS Code, install the *Dev Containers* extension (`ms-vscode-remote.remote-containers`), press `F1`, and choose **Dev Containers: Reopen in Container**.

---

## What Is Inside the Container

| Component | Details |
| --- | --- |
| **R & RStudio Server** | `rocker/verse:4.6.1` (Ubuntu Noble) |
| **Stan & Bayesian stack** | `cmdstanr`, pre-compiled `CmdStan` (`/opt/cmdstan`), `brms`, `bayesplot`, `tidybayes`, `loo`, `projpred`, `shinystan`, `bayestestR`, `BayesFactor`, `HDInterval` |
| **Mixed models & effects** | `lme4`, `lmerTest`, `DHARMa`, `influence.ME`, `trouBBlme4SolveR`, `ordinal`, `emmeans`, `marginaleffects`, `ggeffects`, `performance`, `parameters`, `see`, `languageR` |
| **Data & reporting** | `tidyverse`, `patchwork`, `ggridges`, `viridis`, `knitr`, `rmarkdown`, `bookdown`, `kableExtra`, `DT`, TeX Live |
| **Package reproducibility** | Pre-compiled binaries pinned to Posit Package Manager snapshot `2026-11-30` (see [`install.R`](./install.R)) |

---

## AI Transparency & Licensing

[![AI assistance: moderate](https://img.shields.io/badge/AI_assistance-moderate-8a5a00)](./prompts/AI_TRANSPARENCY.md)

This repository declares AI assistance using the four-level scale adapted from HIFIS and the University of Cologne KI-Richtlinie §9.2 (documented in the [CRC 1252 AI Assistance Levels guide](https://sfb1252.github.io/talks/about/ai-assistance-levels/)). See [prompts/AI_TRANSPARENCY.md](./prompts/AI_TRANSPARENCY.md) for per-component badges, models used, and interaction logs.

- **Code, Dockerfiles, and scripts:** [MIT License](./LICENSE)
- **Written tutorials and documentation:** CC BY 4.0 (attribution appreciated; see [CITATION.cff](./CITATION.cff))
