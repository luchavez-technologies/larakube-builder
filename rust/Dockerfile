# Builder for `larakube new --rust`: Rust toolchain + Node/npm + Laravel CLI for scaffolding.
ARG BASE_IMAGE
ARG NODE_BASE_IMAGE
FROM ${NODE_BASE_IMAGE} AS node

FROM ${BASE_IMAGE}

ARG LARAVEL_CLI_VERSION
ENV COMPOSER_ALLOW_SUPERUSER=1

COPY --from=node /usr/local/ /usr/local/

# jq and openssl are for LaraKube Cloud, whose job runs the runner's entrypoint in this image.
RUN apt-get update && apt-get install -y --no-install-recommends git curl ca-certificates xz-utils jq openssl pkg-config libssl-dev \
    && rm -rf /var/lib/apt/lists/* \
    && arch="$(uname -m)"; \
       case "$arch" in x86_64|amd64) target=x86_64-unknown-linux-musl ;; aarch64|arm64) target=aarch64-unknown-linux-gnu ;; *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; esac; \
       artifact="laravel-cli-${target}.tar.xz"; \
       base="https://github.com/laravel/cli-releases/releases/download/${LARAVEL_CLI_VERSION}"; \
       tmp="$(mktemp -d)"; \
       curl -fsSL "${base}/${artifact}" -o "${tmp}/${artifact}"; \
       curl -fsSL "${base}/sha256.sum" -o "${tmp}/sha256.sum"; \
       (cd "${tmp}" && grep " \*${artifact}$" sha256.sum | sha256sum -c -); \
       tar -xJf "${tmp}/${artifact}" -C "${tmp}"; \
       bin="$(find "${tmp}" -type f -name laravel | head -n1)"; \
       install -m 0755 "$bin" /usr/local/bin/laravel; \
       rm -rf "${tmp}"
