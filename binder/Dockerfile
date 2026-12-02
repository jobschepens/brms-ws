# MyBinder image built on top of the pre-built GHCR workshop container.
# Keeps Binder launches fast by reusing pre-compiled R, brms, and CmdStan
# while adding jupyter-rsession-proxy so ?urlpath=rstudio opens RStudio Server.

FROM ghcr.io/jobschepens/brms-workshop:working

ARG NB_USER=rstudio
ARG NB_UID=1000

ENV NB_USER=${NB_USER} \
    NB_UID=${NB_UID} \
    HOME=/home/${NB_USER} \
    VENV_DIR=/opt/binder-venv \
    PATH="/opt/binder-venv/bin:${PATH}"

USER root

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3-venv \
    python3-dev \
    && rm -rf /var/lib/apt/lists/* \
    && apt-get clean

RUN mkdir -p "${VENV_DIR}" \
    && chown -R "${NB_USER}:${NB_USER}" "${VENV_DIR}"

# Copy repository files into the Binder user's home directory
COPY --chown=${NB_USER}:${NB_USER} . "${HOME}"

USER ${NB_USER}
WORKDIR ${HOME}

RUN python3 -m venv "${VENV_DIR}" \
    && pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir jupyter-server jupyterlab jupyter-rsession-proxy

CMD ["jupyter", "lab", "--ip", "0.0.0.0"]
