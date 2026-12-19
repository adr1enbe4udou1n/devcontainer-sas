FROM mcr.microsoft.com/devcontainers/base:2.2.7-trixie

RUN apt-get update \
    && apt-get install -y --no-install-recommends squid \
    && rm -rf /var/lib/apt/lists/*

COPY squid.conf allowed-domains.txt agent-domains.txt /etc/squid/

USER proxy

EXPOSE 3128

CMD ["squid", "-N", "-d", "1", "-f", "/etc/squid/squid.conf"]
