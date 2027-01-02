# https://github.com/hassio-addons/app-debian-base/pkgs/container/debian-base
ARG BUILD_FROM=ghcr.io/hassio-addons/debian-base:9.7.0

###############################################################################
# Get prebuilt containers from Vaultwarden
###############################################################################

# https://github.com/dani-garcia/vaultwarden/releases
FROM vaultwarden/server:latest AS vaultwarden

###############################################################################
# Build the actual app.
###############################################################################
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Get the Vaultwarden from official images
COPY --from=vaultwarden /vaultwarden /opt/vaultwarden
COPY --from=vaultwarden /web-vault /opt/web-vault
COPY --from=vaultwarden /healthcheck.sh /opt/healthcheck.sh

# add Nginx
# hadolint ignore=DL3009

# https://packages.debian.org/trixie/libmariadb3
# https://packages.debian.org/trixie/libpq5
# https://packages.debian.org/trixie/nginx
RUN \
    apt-get update \
    \
    && apt-get install -y --no-install-recommends \
        libmariadb3=1:11.8.9+ds-0+deb13u1 \
        libpq5=17.12-0+deb13u1 \
        nginx=1.26.3-3+deb13u12 \
    && apt-get clean \
    && rm -f -r \
        /etc/nginx \
    \
    && mkdir -p /var/log/nginx \
    && touch /var/log/nginx/error.log

# Copy root filesystem
COPY rootfs /

# Health check, this one also works if the domain in Vaultwarden has a path
HEALTHCHECK CMD ["/opt/healthcheck.sh"]

# Labels
LABEL \
    maintainer="theodorx7" \
    org.opencontainers.image.title="Vaultwarden" \
    org.opencontainers.image.description="Open source password management solution" \
    org.opencontainers.image.authors="Franck Nijhof <opensource@frenck.dev>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://github.com/theodorx7/app-vaultwarden" \
    org.opencontainers.image.documentation="https://github.com/theodorx7/app-vaultwarden/blob/main/README.md"
