FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    asciidoctor=2.0.26-r2 \
    coreutils=9.11-r3 \
    curl=8.24.0-r0 \
    git=2.56.1-r0 \
    pipx=1.18.16-r0 \
    py3-pip=26.2.1-r1 \
    python3=3.14.11-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

COPY pipx /tmp/pipx

# Each pipx/*/requirements.txt is a pip-compile lock, with hashes, of the
# requirements.in next to it. Install the pip of pipx's shared venv, then each
# app in its own venv. --require-hashes fails the build if a package is missing
# from the lock. The shared venv is created first because pipx passes
# --pip-args to its creation too, and pip is only in the _shared lock. The pip
# backend is explicit because pipx would switch to uv if it were installed.
RUN pipx ensurepath --global \
    && pipx upgrade-shared --global --pip-args="--no-cache-dir --require-hashes --constraint=/tmp/pipx/_shared/requirements.txt" \
    && for app in /tmp/pipx/[!_]*/; do \
        pipx install --backend=pip --global --pip-args="--no-cache-dir --require-hashes --constraint=${app}requirements.txt" "$(sed -e 's/#.*//' -e '/^[[:space:]]*$/d' "${app}requirements.in")" || exit 1; \
    done \
    && rm -rf /tmp/pipx

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
