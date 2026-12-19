FROM mcr.microsoft.com/devcontainers/base:2.2.6-trixie

ARG TARGETARCH
# renovate: datasource=github-releases depName=jdx/mise
ARG MISE_VERSION=2026.11.3
ARG MISE_SHA256_X64=c2f7e814cb39f60b7f67a0ff36cb805e94128bf2dff09d175309d0f095b8cc3b
ARG MISE_SHA256_ARM64=a9a2a66bbbe87ea9cc849e1f006606ae2b34f3d3ba56a54d5cd5d64b6557d164
# renovate: datasource=gitea-releases depName=gitea/gitea-mcp registryUrl=https://gitea.com
ARG GITEA_MCP_VERSION=1.13.0
ARG GITEA_MCP_SHA256_X64=23383ad6adbb7a8a6a848ac736c07de19417d26311c3581160b356db01b3366d
ARG GITEA_MCP_SHA256_ARM64=b12335dbf1590e3f306a376789de192d37e9ae7729c28272081764d0dca87b07
ARG SONARQUBE_MCP_VERSION=1.32.0.5118
ARG SONARQUBE_MCP_SHA256=f64f79bb8ccde5f05ee37d6aa24ab505225c38bc35f051fae665bba6ea0bd421

ENV PATH=/home/vscode/.local/share/mise/shims:$PATH
ENV BASH_ENV=/etc/mise-env.sh
ENV FNOX_CONFIG_DIR=/etc/fnox
ENV FNOX_DAEMON_SOCKET_DIR=/home/vscode/.cache/fnox-daemon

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

COPY ssh_config /etc/ssh/ssh_config.d/10-sandbox-proxy.conf
COPY mise-system.toml /etc/mise/config.toml
COPY fnox.toml /etc/fnox/config.toml
COPY claude-managed-settings.json /etc/claude-code/managed-settings.json
COPY codex-config.toml /etc/codex/config.toml
COPY --chmod=755 xdg-open /usr/local/bin/xdg-open
COPY --chmod=755 cmd.exe /usr/local/bin/cmd.exe
COPY --chmod=755 sandbox-login /usr/local/bin/sandbox-login
COPY claude-plugins /opt/sandbox-plugins

# postAttach rather than postStart: the VS Code browser helper used by xdg-open only exists once VS Code is attached.
LABEL devcontainer.metadata='[{"postAttachCommand":"sandbox-login","customizations":{"vscode":{"extensions":["mistralai.mistral-vibe-code","openai.chatgpt"]}}}]'

RUN install -d -o vscode -g vscode \
        /home/vscode/.claude/projects \
        /home/vscode/.codex \
        /home/vscode/.vibe \
        /home/vscode/.local/share/mise \
        /home/vscode/.local/state/mise \
        /home/vscode/.local/state/sonarqube-mcp \
        /home/vscode/.nuget \
        /home/vscode/.agents/skills \
    && chown -R vscode:vscode /home/vscode/.claude /home/vscode/.local /home/vscode/.agents \
    && echo 'eval "$(mise env --shell bash 2>/dev/null)"' > /etc/mise-env.sh \
    && echo 'eval "$(mise activate bash)"' >> /home/vscode/.bashrc \
    && echo 'eval "$(mise activate zsh)"' >> /home/vscode/.zshrc
