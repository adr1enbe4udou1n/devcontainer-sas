# Tools copied from their official images: Renovate updates the tag and the digest together.
FROM jdxcode/mise:2026.12.16-debian@sha256:dec4e9f65533b5d5c5ade66799c8fdb88cc338e781d28cef3322f345b6925e9a AS mise
FROM gitea/gitea-mcp-server:1.14.0@sha256:56c682920265fd5edec3c8ea46bf8a6e30afe13084159f5a2c5a8f0f46874dc5 AS gitea-mcp
FROM sonarsource/sonarqube-mcp:1.35.0.6306@sha256:1268cc67f0f435c15499906dc912f3af740727f0c29661ec561bbff202d3e9c0 AS sonarqube-mcp
FROM docker:29.10.2-cli@sha256:cc8dfc3346c62e18fef4a763004e6a4a09edbe23c2796b5a531bc416fea27439 AS docker-cli

FROM mcr.microsoft.com/devcontainers/base:2.2.7-trixie@sha256:41ff7ce12ec45f2704f27a6e091831186ad922ec8112e6339425bfefdf5a70f9

ENV PATH=/home/vscode/.local/share/mise/shims:$PATH
ENV BASH_ENV=/etc/mise-env.sh

RUN apt-get update \
    && apt-get install -y --no-install-recommends netcat-openbsd jq openjdk-21-jre-headless \
    && rm -rf /var/lib/apt/lists/* \
    && rm -f /etc/sudoers.d/vscode \
    && install -d /opt/sonarqube-mcp \
    && printf '#!/bin/sh\nexec bao "$@"\n' > /usr/local/bin/vault \
    && chmod 755 /usr/local/bin/vault

COPY --from=mise --chown=root:root --chmod=755 /usr/local/bin/mise /usr/local/bin/mise
COPY --from=gitea-mcp --chown=root:root --chmod=755 /app/gitea-mcp /usr/local/bin/gitea-mcp
COPY --from=sonarqube-mcp --chown=root:root --chmod=644 /app/sonarqube-mcp-server.jar /opt/sonarqube-mcp/sonarqube-mcp-server.jar
# Client only: the daemon is the docker service of docker.yaml.
COPY --from=docker-cli --chown=root:root --chmod=755 /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker-cli --chown=root:root --chmod=755 /usr/local/libexec/docker/cli-plugins /usr/local/libexec/docker/cli-plugins

COPY etc/ssh_config /etc/ssh/ssh_config.d/10-sandbox-proxy.conf
COPY etc/mise-system.toml /etc/mise/config.toml
COPY etc/fnox.toml /etc/fnox/config.toml
COPY agents/claude/managed-settings.json /etc/claude-code/managed-settings.json
COPY agents/codex/config.toml /etc/codex/config.toml
COPY --chmod=755 bin/xdg-open /usr/local/bin/xdg-open
COPY --chmod=755 bin/cmd.exe /usr/local/bin/cmd.exe
COPY --chmod=755 bin/sandbox-login /usr/local/bin/sandbox-login
COPY --chmod=755 bin/sandbox-mcp /usr/local/bin/sandbox-mcp
COPY --chmod=755 bin/sandbox-agent /usr/local/bin/sandbox-agent
RUN for cli in claude codex kilo; do ln -s sandbox-agent "/usr/local/bin/$cli"; done
COPY etc/sandbox.env /etc/sandbox.env
COPY agents/claude/plugins /opt/sandbox-plugins

# Kilo rejects its whole config if a {file:} target is missing: an empty OpenRouter key until sandbox-login fills it.
RUN install -d -o vscode -g vscode \
    /home/vscode/.claude/projects \
    /home/vscode/.codex \
    /home/vscode/.vibe \
    /home/vscode/.local/share/mise \
    /home/vscode/.local/state/mise \
    /home/vscode/.local/state/sonarqube-mcp \
    /home/vscode/.nuget \
    /home/vscode/.agents/skills \
    /home/vscode/.copilot \
    /home/vscode/.config/kilo \
    /home/vscode/.local/share/kilo \
    && install -d -m 700 /home/vscode/.local/share/sandbox-secrets \
    && install -m 600 /dev/null /home/vscode/.local/share/sandbox-secrets/openrouter-api-key \
    && chown -R vscode:vscode /home/vscode/.claude /home/vscode/.config /home/vscode/.local /home/vscode/.agents /home/vscode/.copilot \
    && echo 'eval "$(mise env --shell bash 2>/dev/null)"' > /etc/mise-env.sh \
    && echo 'eval "$(mise activate bash)"' >> /home/vscode/.bashrc \
    && echo 'eval "$(mise activate zsh)"' >> /home/vscode/.zshrc
