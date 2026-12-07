# Copyright 2026 Google LLC
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.

# Pure Antigravity (agy) agent image for AX: no AX runner baked in.
#
# The image installs a pinned Antigravity CLI release into /usr/local/bin at
# build time, alongside Debian packages and /usr/local/bin/ax-launcher.
FROM debian:bookworm-slim@sha256:734a72b3d6142a71993b4bc580ca01d8ca687f77a2c422d96a961d3376b179bc

ARG TARGETARCH
# Pinned Antigravity CLI release from https://antigravity.google/cli/install.sh
# manifests (linux_amd64.json and linux_arm64.json). Update these together on
# regular rebuilds to pick up security fixes.
ARG AGY_VERSION=1.5.25
ARG AGY_BUILD=4542227695927296
ARG AGY_SHA512_AMD64=b14aeb6be86ba4111ed327e18c6b7b624bb17d34dbf9d72b9e3abb77af7caf1108a45fe6f480764f1e95adeb684bc4112642bc0ce4d5a7637a6eef74edf85e0a
ARG AGY_SHA512_ARM64=dc0b974affde9623b159eec34d72fd48f0d220538a7fa60c68ff78615e65b732a3e02069f0c46c3c7d25493a19f9a6da6fe60dd71d35dc3eb1dc5718b747d446

RUN apt-get update && apt-get install -y --no-install-recommends \
        bash \
        ca-certificates \
        curl \
        git \
        jq \
        openssh-client \
        procps \
        python3 \
    && rm -rf /var/lib/apt/lists/*

# Downloads the pinned agy release archive, verifies its SHA-512 checksum
# (matching the official installer), and disables auto-update so a task keeps
# the version it was built with.
RUN set -eu; \
    arch="${TARGETARCH:-$(dpkg --print-architecture)}"; \
    case "${arch}" in \
      amd64) pkg="linux-x64/cli_linux_x64.tar.gz"; sha512="${AGY_SHA512_AMD64}" ;; \
      arm64) pkg="linux-arm/cli_linux_arm64.tar.gz"; sha512="${AGY_SHA512_ARM64}" ;; \
      *) echo "unsupported arch: ${arch}" >&2; exit 1 ;; \
    esac; \
    url="https://storage.googleapis.com/antigravity-public/antigravity-cli/${AGY_VERSION}-${AGY_BUILD}/${pkg}"; \
    curl -fsSL -o /tmp/agy.tar.gz "${url}"; \
    echo "${sha512}  /tmp/agy.tar.gz" | sha512sum -c -; \
    tar -xzf /tmp/agy.tar.gz -C /tmp antigravity; \
    install -m 0755 /tmp/antigravity /usr/local/bin/agy; \
    rm -rf /tmp/agy.tar.gz /tmp/antigravity /root/.cache/antigravity; \
    got="$(agy --version | tr -d '[:space:]')"; \
    test "${got}" = "${AGY_VERSION}" || { echo "got agy ${got}, want ${AGY_VERSION}" >&2; exit 1; }

ENV AGY_CLI_DISABLE_AUTO_UPDATE=true \
    AGY_CLI_VERSION="${AGY_VERSION}"

LABEL org.opencontainers.image.licenses="Apache-2.0 AND LicenseRef-Google-Antigravity-Terms" \
      io.agentexecutor.agy-cli.version="${AGY_VERSION}" \
      io.agentexecutor.agy-cli.terms="This image contains the Google Antigravity CLI, which is proprietary Google software and is not covered by this project's license. Use of it is subject to the Google Terms of Service (https://policies.google.com/terms), the Google Antigravity Additional Terms (https://antigravity.google/terms), and the Google Privacy Policy (https://policies.google.com/privacy). Antigravity collects interaction data as described in those terms."

COPY NOTICE /NOTICE
COPY NOTICE /usr/local/share/doc/agy-cli/NOTICE

COPY ax-harness /usr/local/bin/ax-launcher
RUN chmod 0755 /usr/local/bin/ax-launcher \
    && ln -s ax-launcher /usr/local/bin/ax-harness
