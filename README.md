# keycloak-idp

Keycloak 26.1 acting as the external OIDC Identity Provider. The BFF registers directly with Keycloak as a confidential client, independently of the in-house Auth Server. Users authenticated via Keycloak receive elevated privileges on the Resource Server (`/payments` access).

## Purpose

- External OIDC provider for the BFF's `keycloak` registration
- Issues JWTs accepted by the Resource Server
- Keycloak-authenticated users receive the `PROVIDER_KEYCLOAK` authority, granting access to `/payments`
- Operates standalone — the in-house Auth Server does not federate to Keycloak

## Architecture

```
Browser
   │  redirected here by BFF for Keycloak login
   ▼
oidc-identity-provider (Keycloak, port 8443, HTTPS)
   │  issues authorization code
   ▼
spring-boot-web-bff / spring-boot-mobile-bff
   │  exchanges code for tokens
   ▼
spring-boot-resource-server  (Keycloak JWTs grant PROVIDER_KEYCLOAK authority)
```

The `bff` realm is imported from `config/bff-realm.json` on first startup. It contains two clients and a test user:

| Client | Used by |
|---|---|
| `spring-boot-web-bff` | Web BFF (port 8080) |
| `spring-boot-mobile-bff` | Mobile BFF (port 8082) |

Test user credentials: `user` / `password`

## Running

```bash
# Start the database
docker compose -f docker-compose-database.yaml up -d

# Build and start Keycloak
docker compose up -d --build
```

Keycloak is available at `https://oidc-identity-provider:8443`.
Admin console: `https://oidc-identity-provider:8443/admin` (credentials: `admin` / `admin`)
Management/metrics: port 9000 (exposed as 9001 on the host)

## Configuration

HTTPS is configured via environment variables in `docker-compose.yaml`:

| Variable | Value |
|---|---|
| `KC_HTTPS_CERTIFICATE_FILE` | `/certs/cert.pem` |
| `KC_HTTPS_CERTIFICATE_KEY_FILE` | `/certs/key.pem` |
| `KC_HTTPS_PORT` | `8443` |

The `certs/` directory is volume-mounted from the project root. See the root `README.md` for mkcert setup.

## Caveats

- **Optimized build** — `kc.sh build` runs at Docker image build time (`RUN /opt/keycloak/bin/kc.sh build` in the Dockerfile). `kc.sh start --optimized` skips the build step on startup. If you change Keycloak configuration that requires a rebuild (e.g., enabling new providers), you must run `docker compose up -d --build` to trigger a new image build.

- **Realm import is first-startup only** — `--import-realm` imports `bff-realm.json` only if the realm does not already exist in the database. To re-import after changing the JSON, wipe the database volume:
  ```bash
  docker compose down
  docker volume rm keycloak-idp_external-oidc-provider-db-volume 2>/dev/null || true
  docker compose up -d --build
  ```

- **`sslRequired: external`** — the `bff` realm requires HTTPS for external clients. Accessing Keycloak over plain HTTP from the browser will be rejected.

- **`post.logout.redirect.uris` separator is `##`** — in `bff-realm.json`, multiple post-logout redirect URIs in the `attributes` map must be separated by `##`, not spaces or `+`. Example: `"uri1##uri2##uri3"`. Using any other separator causes Keycloak to treat the entire string as a single URI, resulting in "invalid redirect uri" errors during logout.

- **Management port uses a self-signed keystore** — port 9000 (the Keycloak management/metrics endpoint) uses a self-signed certificate generated at image build time (`conf/server.keystore`). The `curl -fk` flag in the healthcheck bypasses verification for this port. This is acceptable for local development.
