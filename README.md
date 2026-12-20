# outline

[Outline](https://www.getoutline.com) wiki + Postgres + Redis — docs.miikonet.net. Dockhand git stack.

- Port: 16500 → 3000
- Data: named volumes `storage-data`, `database-data`
- Env: full `./.env` kept on the host (not committed — contains secrets: `SECRET_KEY`, `UTILS_SECRET`, `OIDC_CLIENT_SECRET`, `DATABASE_URL`)