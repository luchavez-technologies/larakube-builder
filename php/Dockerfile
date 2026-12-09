# Builder for `larakube new` (Laravel) and `larakube statamic:new`: the Server Side Up image the
# deployed app uses, with Node, npm, Bun, the Laravel CLI, and Statamic CLI already installed.
ARG BASE_IMAGE
FROM ${BASE_IMAGE}

ARG COMPOSER_GLOBAL=""
ARG LARAVEL_CLI_VERSION=""
ENV COMPOSER_ALLOW_SUPERUSER=1

USER root
RUN apk add --no-cache nodejs npm git unzip curl \
    && npm install -g bun \
    && if [ -n "$LARAVEL_CLI_VERSION" ]; then \
         arch="$(uname -m)"; \
         # Laravel CLI v0.5.2 ships no aarch64 musl asset (only gnu). Alpine arm64 needs gcompat to run the gnu binary.
         # If a future release adds aarch64-unknown-linux-musl, prefer it and drop gcompat.
         case "$arch" in x86_64|amd64) target=x86_64-unknown-linux-musl ;; aarch64|arm64) target=aarch64-unknown-linux-gnu; apk add --no-cache gcompat ;; *) echo "Unsupported architecture: $arch" >&2; exit 1 ;; esac; \
         artifact="laravel-cli-${target}.tar.xz"; \
         base="https://github.com/laravel/cli-releases/releases/download/${LARAVEL_CLI_VERSION}"; \
         tmp="$(mktemp -d)"; \
         curl -fsSL "${base}/${artifact}" -o "${tmp}/${artifact}"; \
         curl -fsSL "${base}/sha256.sum" -o "${tmp}/sha256.sum"; \
         (cd "${tmp}" && grep " \*${artifact}$" sha256.sum | sha256sum -c -); \
         tar -xJf "${tmp}/${artifact}" -C "${tmp}"; \
         bin="$(find "${tmp}" -type f -name laravel | head -n1)"; \
         install -m 0755 "$bin" /usr/local/bin/laravel; \
         rm -rf "${tmp}"; \
       fi \
    && if [ -n "$COMPOSER_GLOBAL" ]; then \
         composer config -g bin-dir /usr/local/bin \
         && composer global require ${COMPOSER_GLOBAL} \
         && composer clear-cache; \
       fi
