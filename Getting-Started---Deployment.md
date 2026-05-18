# Getting Started — Deployment

## Prerequisites

- VPS with Docker Engine 24+ and Docker Compose v2
- [Authentik](https://goauthentik.io) instance (can run on the same VPS)
- [Nginx Proxy Manager](https://nginxproxymanager.com) for SSL and forward auth
- A domain name pointing to your VPS

## Step 1: Clone the repository

```bash
git clone https://github.com/niels-emmer/time-keeper.git /opt/time-keeper
cd /opt/time-keeper
```

## Step 2: Create the `.env` file

A shared secret is required so the frontend nginx container can forward requests to the backend without those requests being rejected as coming from an unauthenticated source.

```bash
echo "INTERNAL_PROXY_SECRET=$(openssl rand -hex 32)" > .env
```

Keep this value secret — it is an internal service credential, not a user password.

## Step 3: Start the containers

```bash
APP_VERSION=$(git describe --tags --abbrev=0) docker compose up -d --build
```

This starts two containers:

| Container | Role | Port |
|-----------|------|------|
| `frontend` | nginx serving the React SPA; proxies `/api/*` to backend | `0.0.0.0:38521` |
| `backend` | Express API + SQLite | Internal only (`backend:3001`) |
| `backend` (api port) | Direct backend access for native apps | `127.0.0.1:38522` |

Verify:

```bash
docker compose ps
docker compose logs backend      # should show "Database migrations applied"
curl http://localhost:38521      # should return the app HTML
```

## Step 4: Configure Authentik

See [[Integration - Authentication]] for the full walkthrough. Summary:

1. Create a **Proxy Provider** → mode: *Forward auth (single application)*, external host: `https://timekeeper.yourdomain.com`
2. Create an **Application** linked to that provider
3. Add the application to your existing **proxy outpost**

## Step 5: Configure Nginx Proxy Manager

Add a proxy host:

- **Forward Hostname/IP:** your server's LAN IP (use `ip a`; **not** `127.0.0.1` if NPM runs in Docker)
- **Forward Port:** `38521`
- **SSL:** enabled, force HTTPS
- **Advanced tab:** paste the standard Authentik NPM forward auth template

See [[Integration - Authentication]] for the exact NPM config block.

## Step 6: Verify

Open `https://timekeeper.yourdomain.com`. You should be redirected to Authentik's login. After logging in you land on the Time Keeper home screen.

## Updating

```bash
cd /opt/time-keeper
git pull
APP_VERSION=$(git describe --tags --abbrev=0) docker compose up -d --build
```

The SQLite database is preserved in the `db-data` Docker volume across rebuilds.

## Backup

```bash
mkdir -p /opt/time-keeper/backups
docker compose cp backend:/data/time-keeper.db \
  /opt/time-keeper/backups/time-keeper-$(date +%Y%m%d).db
```

**Daily cron:**

```cron
0 2 * * * cd /opt/time-keeper && docker compose cp backend:/data/time-keeper.db backups/time-keeper-$(date +\%Y\%m\%d).db
```

## Restore

```bash
docker compose stop backend
docker compose cp /opt/time-keeper/backups/time-keeper-YYYYMMDD.db \
  backend:/data/time-keeper.db
docker compose start backend
```
