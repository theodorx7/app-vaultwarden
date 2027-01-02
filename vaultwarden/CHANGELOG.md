## 1.38.0.2

- Replaced the URL-based availability check with a health-check script that now works correctly when Vaultwarden is hosted under a subpath (for example, https://example.com/vault)
- Applied upstream NGINX configuration updates that improve web interface performance and apply renewed SSL certificates without restarting the app
- Base image ghcr.io/hassio-addons/debian-base updated to 9.7.0
- Updated the libmariadb3 package to 1:11.8.10+ds-0+deb13u1

## 1.38.0.1

- Applied the upstream NGINX configuration update ([hassio-addons/app-vaultwarden@864c194](https://github.com/hassio-addons/app-vaultwarden/commit/864c1940949297d43040a076e99c3e8fdf80e9c0)).
- The libmariadb-dev-compat package has been replaced with libmariadb3 of the same version 1:11.8.9+ds-0+deb13u1 to match the official `dani-garcia/vaultwarden` image
- Removed the sqlite3 package: it was only required for backups via the admin panel until April 2021 — after Vaultwarden switched to built-in SQLite with VACUUM INTO, it is no longer used and is absent from the official image
- Added application-level watchdog: Supervisor now also probes Vaultwarden's /alive endpoint over HTTP/HTTPS and restarts the app if it stops responding, in addition to monitoring the Docker container state

## 1.38.0

- Update to latest version from `dani-garcia/vaultwarden` – [release notes](https://github.com/dani-garcia/vaultwarden/releases)
- Base image ghcr.io/hassio-addons/debian-base updated to 9.6.0
- nginx updated to 1.26.3-3+deb13u12
