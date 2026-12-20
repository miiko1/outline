# outline

[Outline](https://www.getoutline.com) — team wiki + knowledge base at **docs.miikonet.net**
(Caddy → `192.168.1.50:16500`), with Postgres and Redis. Real-time collaborative markdown,
collections, search, and SSO via the homelab Keycloak. Deployed as a Dockhand git stack on the
Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `outline` | `docker.getoutline.com/outlinewiki/outline:latest` | web app, port 3000 |
| `postgres` | `postgres:18` | internal only (`expose: 5432`), user/pass/db hardcoded in compose (`user`/`pass`/`outline`) |
| `redis` | `redis:latest` | internal only (`expose: 6379`), configured via committed `redis.conf` |

## Architecture

```
Caddy (docs.miikonet.net) ──> 192.168.1.50:16500 ──> outline:3000 ──┬── postgres:5432 (expose only)
                                                                    └── redis:6379   (expose only)
Uploads: storage-data (named) -> /var/lib/outline/data
DB:      database-data (named) -> /var/lib/postgresql
```

All three services load the same `./.env` (`env_file`); only Outline publishes a port. Outline
talks to Postgres via `DATABASE_URL` and Redis via `REDIS_URL`, both on the default compose
network.

### Ports

- `16500:3000` — web UI (public via `docs.miikonet.net`)
- Postgres/Redis are `expose`d only — not reachable from the host network.

### Volumes

| Volume/Bind | Mount | Notes |
| --- | --- | --- |
| `storage-data` (named) | `/var/lib/outline/data` | uploads, attachments |
| `database-data` (named) | `/var/lib/postgresql` | Postgres data |
| `./redis.conf` (bind) | `/redis.conf` | committed Redis config (repo copy is an empty dir placeholder — the host stack dir holds the actual file; defaults work) |

### Environment

Full `./.env` kept on the host (not committed — see `.env.example`), loaded via `env_file` by all
three services. Notable keys:

- `SECRET_KEY`, `UTILS_SECRET` — Outline crypto secrets (generate with `openssl rand -hex 32`)
- `DATABASE_URL` — points at the `postgres` service
- `OIDC_*` — SSO via homelab Keycloak (realm `miikonet` at `auth.miikonet.net`);
  `OIDC_CLIENT_SECRET` shared with the Keycloak client
- `URL` — public base URL (`https://docs.miikonet.net`)

## Prerequisites

- Docker Engine + Compose v2; ~1 GB RAM.
- Postgres + Redis are bundled — no external services needed.
- Reverse proxy with TLS (Caddy here); Outline wants `FORCE_HTTPS=true` and correct
  `X-Forwarded-*` headers, and `URL` must match the public URL.
- For SSO: a Keycloak realm/client with redirect URI `https://<host>/auth/oidc.callback`.

## Setup from scratch

### 1. Directory layout

```
outline/
├── compose.yaml      # the stack (committed)
├── redis.conf        # mounted at /redis.conf (host file; empty dir in repo)
├── .env              # secrets + config — not committed
└── .env.example
```

### 2. Configure `.env`

```bash
cp .env.example .env
# then set at minimum:
#   SECRET_KEY / UTILS_SECRET  -> openssl rand -hex 32 (each)
#   URL                        -> your public https URL
#   OIDC_CLIENT_SECRET         -> from your Keycloak client
```

Key variables (full list in `.env.example`):

| Variable | Purpose | Example |
| --- | --- | --- |
| `URL` | public base URL | `https://docs.miikonet.net` |
| `SECRET_KEY`, `UTILS_SECRET` | crypto secrets (changing invalidates sessions/content) | `openssl rand -hex 32` |
| `DATABASE_URL` | Postgres connection | `postgres://user:pass@postgres:5432/outline` |
| `REDIS_URL` | Redis connection | `redis://redis:6379` |
| `FILE_STORAGE` / `FILE_STORAGE_LOCAL_ROOT_DIR` | local uploads | `local` / `/var/lib/outline/data` |
| `OIDC_*` | Keycloak SSO (auth/token/userinfo URIs, client id/secret) | see `.env.example` |
| `FORCE_HTTPS` | redirect http→https | `true` |

### 3. compose.yaml

```yaml
services:
  outline:
    image: docker.getoutline.com/outlinewiki/outline:latest
    env_file: ./.env
    ports:
      - "16500:3000"
    volumes:
      - storage-data:/var/lib/outline/data
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  redis:
    image: redis:latest
    env_file: ./.env
    expose:
      - "6379"
    volumes:
      - ./redis.conf:/redis.conf
    command: ["redis-server", "/redis.conf"]
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 30s
      retries: 3
    restart: unless-stopped

  postgres:
    image: postgres:18
    env_file: ./.env
    expose:
      - "5432"
    volumes:
      - database-data:/var/lib/postgresql
    healthcheck:
      test: ["CMD", "pg_isready", "-d", "outline", "-U", "user"]
      interval: 30s
      timeout: 20s
      retries: 3
    environment:
      POSTGRES_USER: 'user'
      POSTGRES_PASSWORD: 'pass'
      POSTGRES_DB: 'outline'
    restart: unless-stopped

volumes:
  https-portal-data:
  storage-data:
  database-data:
```

(No top-level `name:` — the compose project is named after the directory, `outline`.)

### 4. Validate and start

```bash
docker compose config
docker compose up -d
docker compose logs -f outline   # first boot runs migrations
```

## Usage

- **Web UI**: `https://docs.miikonet.net` — sign in via the OIDC button (Keycloak). Collections
  and documents are managed in the UI; API tokens under Settings → API.
- **API** (verified live): Outline's API is `POST /api/<resource>.<method>`, authenticated with an
  API token (`ol_…`, from Settings → API) as `Authorization: Bearer`:

```bash
BASE=https://docs.miikonet.net
TOK=ol_<api-token>
# list documents (verified: 401 without token)
curl -s -X POST "$BASE/api/documents.list" -H "Authorization: Bearer $TOK" \
  -H "Content-Type: application/json" -d '{"query":""}'
# current user
curl -s -X POST "$BASE/api/auth.info" -H "Authorization: Bearer $TOK" -H "Content-Type: application/json" -d '{}'
# one document by id
curl -s -X POST "$BASE/api/documents.info" -H "Authorization: Bearer $TOK" \
  -H "Content-Type: application/json" -d '{"id":"<document-id>"}'
```

- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # upgrade (migrations on boot)
docker compose logs -f outline
```

## Healthchecks & troubleshooting

- Redis (`redis-cli ping`) and Postgres (`pg_isready -d outline -U user`) have healthchecks; the
  Outline service itself has none — watch its logs for "app listening".
- **Login loop / wrong URLs**: `URL` must match the public URL exactly and the proxy must forward
  `X-Forwarded-Proto`; `FORCE_HTTPS=true` + double TLS termination cause loops.
- **OIDC logins break**: the Keycloak client's redirect URI must match
  `https://docs.miikonet.net/auth/oidc.callback` exactly; check `OIDC_CLIENT_SECRET` matches the
  client.
- **Uploads fail**: `FILE_STORAGE=local` writes to `storage-data`; check volume space/permissions.
- **DB connection errors**: `DATABASE_URL` must use the compose service name `postgres` and the
  hardcoded creds (`user`/`pass`); creds are baked into `database-data` at first init.

## Operations & gotchas

- **Backups**: `database-data` (wiki content lives in Postgres) + `storage-data` (uploads).
  `pg_dump` the `outline` DB before upgrades:

```bash
docker compose exec -T postgres pg_dump -U user outline > outline-$(date +%F).dump
docker run --rm -v outline_storage-data:/data -v $PWD:/backup alpine tar czf /backup/outline-storage.tgz -C /data .
```

- **Upgrades**: bump the image, `docker compose pull && docker compose up -d`; Outline runs
  migrations on boot. Keep `.env` secrets stable — changing `SECRET_KEY`/`UTILS_SECRET` invalidates
  existing encrypted content and sessions.
- **CSP/nonce**: Caddy injects `X-CSP-Nonce {uuid}` for `docs.miikonet.net`; the commented
  `FORCE_HTTPS` and CSP lines in compose/Caddyfile are leftovers from that setup.
- **Deploy here**: Dockhand git stack; `.env` stays on the host (env_file_path=.env).