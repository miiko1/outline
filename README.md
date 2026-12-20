# outline

[Outline](https://www.getoutline.com) — team wiki + knowledge base at **docs.miikonet.net**
(Caddy → `192.168.1.50:16500`), with Postgres and Redis. Deployed as a Dockhand git stack on the
Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `outline` | `docker.getoutline.com/outlinewiki/outline:latest` | web app, port 3000 |
| `postgres` | `postgres:18` | internal only (`expose: 5432`), user/pass/db hardcoded in compose (`user`/`pass`/`outline`) |
| `redis` | `redis:latest` | internal only (`expose: 6379`), configured via committed `redis.conf` |

## Ports

- `16500:3000` — web UI (public via `docs.miikonet.net`)
- Postgres/Redis are `expose`d only — not reachable from the host network.

## Volumes

| Volume/Bind | Mount | Notes |
| --- | --- | --- |
| `storage-data` (named) | `/var/lib/outline/data` | uploads, attachments |
| `database-data` (named) | `/var/lib/postgresql` | Postgres data |
| `./redis.conf` (bind) | `/redis.conf` | committed Redis config |

## Environment

Full `./.env` kept on the host (not committed — contains secrets), loaded via `env_file` by all
three services. Notable keys:

- `SECRET_KEY`, `UTILS_SECRET` — Outline crypto secrets (generate with `openssl rand -hex 32`)
- `DATABASE_URL` — points at the `postgres` service
- `OIDC_*` — SSO via homelab Keycloak (`auth.miikonet.net`); `OIDC_CLIENT_SECRET` shared with the
  Keycloak client
- `URL` — public base URL (`https://docs.miikonet.net`)

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack. Outline waits for `postgres` + `redis` (`depends_on`).

## Operations & gotchas

- **Backups**: `database-data` (wiki content lives in Postgres) + `storage-data` (uploads).
  `pg_dump` the `outline` DB before upgrades.
- **Upgrades**: bump the image, `docker compose pull && docker compose up -d`; Outline runs
  migrations on boot. Keep `.env` secrets stable — changing `SECRET_KEY`/`UTILS_SECRET` invalidates
  existing encrypted content and sessions.
- **CSP/nonce**: Caddy injects `X-CSP-Nonce {uuid}` for `docs.miikonet.net`; the commented
  `FORCE_HTTPS` and CSP lines in compose/Caddyfile are leftovers from that setup.
- **OIDC**: if logins break, check the Keycloak client's redirect URI matches
  `https://docs.miikonet.net/auth/oidc.callback` exactly.