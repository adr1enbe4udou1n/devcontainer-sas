FROM mcr.microsoft.com/devcontainers/base:2.2.7-trixie

ARG TARGETARCH
# renovate: datasource=github-releases depName=jdx/mise extractVersion=^v(?<version>.+)$
ARG MISE_VERSION=2026.12.16
ARG MISE_SHA256_X64=18b1203efc742337a38bac69d0ad0e083ac1209c1f0f5ba63d69cce79d5cc3c5
ARG MISE_SHA256_ARM64=2080b1cbac90a3a6304233138ef5387229c03da188a063cc1aa3ff02b532ce2f
# renovate: datasource=gitea-releases depName=gitea/gitea-mcp extractVersion=^v(?<version>.+)$ registryUrl=https://gitea.com
ARG GITEA_MCP_VERSION=1.14.0
ARG GITEA_MCP_SHA256_X64=38936d2c533e956caa70e986c3698f4923c57bde4c12c5b1aff59e30d3943656
ARG GITEA_MCP_SHA256_ARM64=5824a129377fa1ef683d399c86b7126d1cf0a444eedc46fe6509381e0b149382
# renovate: datasource=github-releases depName=SonarSource/sonarqube-mcp-server versioning=loose
ARG SONARQUBE_MCP_VERSION=1.35.0.6306
ARG SONARQUBE_MCP_SHA256=d07b04106c89643d7f35415af669108017713753b079c423c7fcb2864e04ba06

ENV PATH=/home/vscode/.local/share/mise/shims:$PATH
ENV BASH_ENV=/etc/mise-env.sh

RUN apt-get update \
    && apt-get install -y --no-install-recommends netcat-openbsd jq openjdk-21-jre-headless \
    && rm -rf /var/lib/apt/lists/* \
    && rm -f /etc/sudoers.d/vscode \
    && case "$TARGETARCH" in \
    amd64) mise_arch=x64; mise_sha256="$MISE_SHA256_X64"; \
    gitea_mcp_arch=x86_64; gitea_mcp_sha256="$GITEA_MCP_SHA256_X64" ;; \
    arm64) mise_arch=arm64; mise_sha256="$MISE_SHA256_ARM64"; \
    gitea_mcp_arch=arm64; gitea_mcp_sha256="$GITEA_MCP_SHA256_ARM64" ;; \
    *) echo "Architecture non prise en charge : $TARGETARCH" >&2; exit 1 ;; \
    esac \
    && install -d -o vscode -g vscode /opt/mise/bin \
    && curl -fsSL -o /opt/mise/bin/mise "https://github.com/jdx/mise/releases/download/v${MISE_VERSION}/mise-v${MISE_VERSION}-linux-${mise_arch}" \
    && echo "${mise_sha256}  /opt/mise/bin/mise" | sha256sum -c - \
    && chown vscode:vscode /opt/mise/bin/mise \
    && chmod 755 /opt/mise/bin/mise \
    && ln -s /opt/mise/bin/mise /usr/local/bin/mise \
    && printf '#!/bin/sh\nexec bao "$@"\n' > /usr/local/bin/vault \
    && chmod 755 /usr/local/bin/vault \
    && curl -fsSL -o /tmp/gitea-mcp.tar.gz "https://gitea.com/gitea/gitea-mcp/releases/download/v${GITEA_MCP_VERSION}/gitea-mcp_Linux_${gitea_mcp_arch}.tar.gz" \
    && echo "${gitea_mcp_sha256}  /tmp/gitea-mcp.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/gitea-mcp.tar.gz -C /usr/local/bin gitea-mcp \
    && chown root:root /usr/local/bin/gitea-mcp \
    && chmod 755 /usr/local/bin/gitea-mcp \
    && rm /tmp/gitea-mcp.tar.gz \
    && install -d /opt/sonarqube-mcp \
    && curl -fsSL -o /opt/sonarqube-mcp/sonarqube-mcp-server.jar "https://binaries.sonarsource.com/Distribution/sonarqube-mcp-server/sonarqube-mcp-server-${SONARQUBE_MCP_VERSION}.jar" \
    && echo "${SONARQUBE_MCP_SHA256}  /opt/sonarqube-mcp/sonarqube-mcp-server.jar" | sha256sum -c - \
    && chmod 644 /opt/sonarqube-mcp/sonarqube-mcp-server.jar

COPY etc/ssh_config /etc/ssh/ssh_config.d/10-sandbox-proxy.conf
COPY etc/mise-system.toml /etc/mise/config.toml
COPY etc/fnox.toml /etc/fnox/config.toml
COPY agents/claude/managed-settings.json /etc/claude-code/managed-settings.json
COPY agents/codex/config.toml /etc/codex/config.toml
COPY --chmod=755 bin/xdg-open /usr/local/bin/xdg-open
COPY --chmod=755 bin/cmd.exe /usr/local/bin/cmd.exe
COPY --chmod=755 bin/sandbox-login /usr/local/bin/sandbox-login
COPY --chmod=755 bin/sandbox-mcp /usr/local/bin/sandbox-mcp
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
