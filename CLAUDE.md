# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Docker boilerplate for deploying a Node.js application behind a Caddy reverse proxy. Two-container architecture orchestrated with Docker Compose.

## Architecture

```
docker-compose.yml
├── app service      → Node.js 24 Alpine (./app/Dockerfile)
│   ├── Runs: npm run ${ENV}  (dev or prod)
│   ├── Mounts: ./app:/app/app (live reload)
│   └── Excludes: node_modules, dist (container-only)
│
└── server service   → Caddy 2.10.2 Alpine (./server/Dockerfile)
    ├── Ports: 80, 443
    ├── Dev:  internal TLS, debug logging, reverse_proxy app:2000
    └── Prod: automatic HTTPS via Let's Encrypt, reverse_proxy app:2000
```

## Commands

```bash
# Setup: copy and configure environment
cp .env.example .env   # Set ENV=dev or ENV=prod

# Start (build and run detached)
docker compose up -d --build

# Rebuild after Dockerfile or dependency changes
docker compose down && docker compose up -d --build

# Logs
docker logs --follow --tail 100 app
docker logs --follow --tail 100 server
```

## Configuration

- **Environment**: `.env` file (copied from `.env.example`). `ENV` variable controls dev/prod mode for both the app npm script and which Caddyfile is mounted (`./server/${ENV}/Caddyfile`).
- **Dev Caddyfile** (`server/dev/Caddyfile`): Debug mode, internal TLS cert, proxies `localhost` to `app:2000`.
- **Prod Caddyfile** (`server/prod/Caddyfile`): Auto HTTPS, proxies domain to `app:2000`. Update `app.domain.com` to actual domain.
- **App**: `./app/` contains the Node.js app. Must have `dev` and `prod` npm scripts in `package.json`, and listen on port 2000. Dev mode uses `node --watch` for auto-restart.
