# Docker Boilerplate

Node.js + Caddy reverse proxy, orchestrated with Docker Compose.

## Setup

```bash
cp .env.example .env
docker compose up -d --build
```

Open https://localhost (accept the self-signed cert).

## Your app

Replace `app/app.mjs` and `app/package.json` with your own code. Your app should listen on port **2000**.

Dev mode uses `node --watch` for auto-restart on file changes.

## Logs

```bash
docker logs --follow --tail 100 app
docker logs --follow --tail 100 server
```

## Production

1. In `.env`, set `ENV=prod`
2. In `server/prod/Caddyfile`, replace `app.domain.com` with your domain
3. Rebuild: `docker compose down && docker compose up -d --build`

Caddy handles HTTPS automatically via Let's Encrypt.
