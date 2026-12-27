# Builder for `larakube new` (Laravel) and `larakube statamic:new`: the Server Side Up image the
# deployed app uses, with Node, npm, Bun, the Laravel CLI, the Statamic CLI and the PHP extensions
# Statamic needs (GD, EXIF) already installed.
ARG BASE_IMAGE
ARG CLI_BUILD_IMAGE=docker.io/library/alpine:3.24
FROM ${CLI_BUILD_IMAGE} AS laravel-cli-build

ARG TARGETARCH
ARG LARAVEL_CLI_VERSION=""
ARG LARAVEL_CLI_SOURCE_COMMIT=""
RUN apk add --no-cache curl git tar xz \
    && if [ -n "$LARAVEL_CLI_VERSION" ]; then \
         if [ "$TARGETARCH" = "arm64" ]; then \
           apk add --no-cache build-base; \
           git clone --depth 1 --branch "$LARAVEL_CLI_VERSION" https://github.com/laravel/cli.git /tmp/laravel-cli; \
           test "$(git -C /tmp/laravel-cli rev-parse HEAD)" = "$LARAVEL_CLI_SOURCE_COMMIT"; \
           cd /tmp/laravel-cli; \
           rustup target add aarch64-unknown-linux-musl; \
           cargo build --locked --release --target aarch64-unknown-linux-musl; \
           install -D -m 0755 target/aarch64-unknown-linux-musl/release/laravel /out/laravel; \
         else \
           artifact="laravel-cli-x86_64-unknown-linux-musl.tar.xz"; \
           base="https://github.com/laravel/cli-releases/releases/download/${LARAVEL_CLI_VERSION}"; \
           tmp="$(mktemp -d)"; \
           curl -fsSL "${base}/${artifact}" -o "${tmp}/${artifact}"; \
           curl -fsSL "${base}/sha256.sum" -o "${tmp}/sha256.sum"; \
           (cd "${tmp}" && grep " \*${artifact}$" sha256.sum | sha256sum -c -); \
           tar -xJf "${tmp}/${artifact}" -C "${tmp}"; \
           bin="$(find "${tmp}" -type f -name laravel | head -n1)"; \
           install -D -m 0755 "$bin" /out/laravel; \
           rm -rf "${tmp}"; \
         fi; \
       fi

FROM ${BASE_IMAGE}

ARG COMPOSER_GLOBAL=""
ENV COMPOSER_ALLOW_SUPERUSER=1

USER root
# Statamic resizes images with GD and reads their EXIF data, and `statamic new` fails without GD.
# Both are common in Laravel apps too, so they are here once instead of installed on every run.
RUN install-php-extensions gd exif
# bash, jq and openssl are for LaraKube Cloud, whose job runs the runner's entrypoint in this image.
RUN apk add --no-cache nodejs npm git unzip curl bash jq openssl \
    && npm install -g bun \
    && if [ -n "$COMPOSER_GLOBAL" ]; then \
         composer config -g bin-dir /usr/local/bin \
         && composer global require ${COMPOSER_GLOBAL} \
         && composer clear-cache; \
       fi

COPY --from=laravel-cli-build /out/laravel /usr/local/bin/laravel
