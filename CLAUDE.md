# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Keycloak 26.1 OIDC Identity Provider running on Docker with a PostgreSQL backend. Used as the external IdP that the BFF registers with directly as a confidential client.

## Commands

```bash
# Start database first
docker compose -f docker-compose-database.yaml up -d

# Build and start Keycloak
docker compose up -d --build
```

## Key Configuration

| Setting | Value |
|---|---|
| HTTPS port | 8443 (host: 8443) |
| Management/metrics port | 9000 (host: 9001) |
| Admin credentials | admin / admin |
| DB | PostgreSQL 16 on `oidc-identity-provider-db:5432` |
| Network | `identity-net` — 10.5.0.0/16 (Keycloak: .6, DB: .8) |

## Key Notes

- **HTTPS only** — Keycloak runs on HTTPS port 8443 using mkcert certificates volume-mounted from the project root `certs/` directory (`KC_HTTPS_CERTIFICATE_FILE`, `KC_HTTPS_CERTIFICATE_KEY_FILE`). HTTP is disabled.
- **Realm import** — place realm JSON files in `config/`; they are copied to `/opt/keycloak/data/import/` at build time and loaded via `--import-realm` on first startup. Changing the JSON has no effect unless the Keycloak DB volume is wiped and the container is rebuilt.
- **Optimized build** — `kc.sh build` runs at Docker build time; `kc.sh start --optimized` skips re-build on startup. Rebuilding the image is required when Keycloak configuration that affects the build changes (e.g., new providers).
- **Self-signed keystore** — `conf/server.keystore` (generated at build time, password `password`) is used by the management port (9000) only. The main HTTPS port uses the mkcert cert.
- **`sslRequired: external`** — the `bff` realm enforces HTTPS for external clients. Do not set it to `none` in any environment where security matters.
- **`post.logout.redirect.uris` separator is `##`** — multiple values in the `attributes` map must be `##`-separated (e.g. `"uri1##uri2"`). Spaces or `+` are treated as part of the URI string, not as separators, causing "invalid redirect uri" errors at logout.
- **fake-smtp-server** dependency — declared in `docker-compose.yaml` but defined externally; required for Keycloak email features (password reset etc.).
- **No custom themes or providers** — uses default Keycloak UI and built-in providers.
- **`provider` claim** — both BFF clients (`spring-boot-web-bff`, `spring-boot-mobile-bff`) have a `protocolMappers` entry of type `oidc-hardcoded-claim-mapper` that adds `"provider": "keycloak"` to every access token. The resource server reads this claim to grant the `PROVIDER_KEYCLOAK` authority that gates `/api/payments`.
