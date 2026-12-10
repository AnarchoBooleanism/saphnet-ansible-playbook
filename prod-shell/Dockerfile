# Container for running the Ansible playbooks in, with all necessary packages included
## Python venv build stage
FROM debian:13.8-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0 AS venv-builder
COPY --from=ghcr.io/astral-sh/uv:0.13.14@sha256:c27ad011934a5ce853963fef628d402706dac38f6621bf9ccdae416e8fb225e8 /uv /uvx /bin/

WORKDIR /setup
ENV UV_COMPILE_BYTECODE=1
ENV UV_LINK_MODE=copy
ENV UV_PROJECT_ENVIRONMENT="/opt/venv"
ENV UV_PYTHON_INSTALL_DIR="/opt/python"
ENV PATH="$UV_PROJECT_ENVIRONMENT/bin:/opt/python/bin:$PATH"

COPY pyproject.toml uv.lock .python-version ./
RUN mkdir -p /opt/venv /opt/python && \
    uv sync --frozen --no-install-project
    
## Main build stage
FROM debian:13.8-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

# Set up base environment
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates wget curl nano gnupg git openssh-server sshpass \
    nix gosu passwd \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

COPY --from=venv-builder /opt/python /opt/python
COPY --from=venv-builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:/opt/python/bin:$PATH"

# renovate: datasource=github-tags depName=NixOS/nixpkgs
ARG NIXPKGS_VERSION=26.05

# Configure nix
RUN nix-channel --add https://nixos.org/channels/nixos-$NIXPKGS_VERSION nixpkgs \
    && nix-channel --update
COPY nix.conf /etc/nix/

# Entrypoint
COPY entrypoint.sh /usr/local/bin
RUN chmod +x /usr/local/bin/entrypoint.sh

ENV HOME="/home/ansible"
ENV ANSIBLE_LOCAL_TEMP="/tmp"
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]