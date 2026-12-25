FROM ubuntu:latest

USER root

RUN apt-get update \
    && apt-get install -y ansible-core openssh-client \
    && rm -rf /var/lib/apt/lists/*

RUN if ! id vscode >/dev/null 2>&1; then \
    useradd -m -s /bin/bash vscode; \
    fi