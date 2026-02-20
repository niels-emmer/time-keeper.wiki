# Integration — Docker

## Service map

| Service | Built from | Internal port | Host port | Role |
|---------|-----------|---------------|-----------|------|
| `frontend` | `packages/frontend/Dockerfile` | 80 | `0.0.0.0:38521` | Serves React SPA; proxies `/api/*` to backend |
| `backend` | `packages/backend/Dockerfile` | 3001 | — (internal only) | Express API + SQLite |

Auth is **not** a Docker service — it runs in your existing Authentik stack, integrated via NPM forward auth.

## Network layout

Both services share the `app` bridge network. The frontend exposes port `38521` on all interfaces so NPM can reach it via the server's LAN IP.

```
Internet
  └── NPM (SSL + Authentik forward auth)
        └── 192.168.x.x:38521 (frontend nginx)
              └── /api/* → backend:3001 (Express)
```

> **Important:** Do not bind to `127.0.0.1:38521` if NPM itself runs in Docker — it will resolve to NPM's own loopback. Use `"38521:80"` (all interfaces) in `docker-compose.yml`.

## Volumes

| Volume | Mount point | Contents |
|--------|------------|----------|
| `db-data` | `/data` in `backend` | `time-keeper.db` — the SQLite database |

**Backup:**
```bash
docker compose cp backend:/data/time-keeper.db ./backup.db
```

## Build contexts

Both Dockerfiles use the **repo root** as build context. This is required because both depend on `packages/shared/`. The build compiles `shared` first, then the target package.

## Environment variables

| Variable | Where | Purpose |
|----------|-------|---------|
| `APP_VERSION` | Build arg | Git tag baked into backend image; shown in Settings → About. Falls back to `"dev"`. |
| `DEV_USER_ID` | Shell env (dev only) | Bypasses auth; all data stored under this email |

```bash
# Production build with version tag
APP_VERSION=$(git describe --tags --abbrev=0) docker compose up -d --build
```

## Compose files

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Production |
| `docker-compose.dev.yml` | Dev overlay — hot reload, no auth, `DEV_USER_ID=dev@localhost` |

```bash
# Development
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

## Manual verification

```bash
# Health check (no auth)
docker compose exec backend wget -qO- http://localhost:3001/api/health

# Info endpoint (with auth header)
docker compose exec backend wget -qO- http://localhost:3001/api/info \
  --header="X-authentik-email: you@example.com"

# User settings (weeklyGoalHours + roundingIncrementMinutes)
curl -s http://localhost:38521/api/settings \
  -H "X-authentik-email: you@example.com"
```
