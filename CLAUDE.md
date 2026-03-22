# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Keycloak 26.1 OIDC Identity Provider running on Docker with a PostgreSQL backend. Used as the external IdP that the in-house Auth Server (and optionally the BFF directly) federates to.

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
| HTTP port | 8081 |
| Management/metrics port | 9000 (host: 9001) |
| Admin credentials | admin / admin |
| DB | PostgreSQL 16 on `oidc-identity-provider-db:5432` |
| Network | `identity-net` — 10.5.0.0/16 (Keycloak: .6, DB: .8) |

## Key Notes

- **Realm import** — place realm JSON files in `config/`; they are copied to `/opt/keycloak/data/import/` at build time and loaded via `--import-realm` on startup. The directory currently only contains `.gitkeep`.
- **Optimized build** — `kc.sh build` runs at Docker build time; `kc.sh start --optimized` skips re-build on startup.
- **Self-signed keystore** — generated at build time (`conf/server.keystore`, password `password`). For local dev only.
- **fake-smtp-server** dependency — referenced in `docker-compose.yaml` but not defined in this directory; must be provided by a parent compose file or external service.
- **No custom themes or providers** — uses default Keycloak UI and built-in providers.
- `KC_HTTP_ENABLED=true` and `KC_HOSTNAME_STRICT_HTTPS=false` are set for local development convenience; tighten for production.
