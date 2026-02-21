# Getting Started — Local Development

## Prerequisites

- **Node.js 22+** ([nvm](https://github.com/nvm-sh/nvm) or [fnm](https://github.com/Schniz/fnm) recommended)
- **Yarn 4** via Corepack: `corepack enable`
- Docker (optional — only needed for Option B)

## Option A: Run directly (fastest)

```bash
# 1. Clone and install
git clone https://github.com/niels-emmer/time-keeper.git
cd time-keeper
yarn install

# 2. Start the backend (Terminal 1)
DEV_USER_ID=you@example.com yarn workspace @time-keeper/backend dev
# → API on http://localhost:3001

# 3. Start the frontend (Terminal 2)
yarn workspace @time-keeper/frontend dev
# → UI on http://localhost:5173
```

Open http://localhost:5173. Auth is bypassed — all data is stored under the `DEV_USER_ID` email.

The frontend Vite dev server proxies `/api/*` to `http://localhost:3001` automatically.

## Option B: Run with Docker Compose (dev mode)

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up
```

- Frontend: http://localhost:5173
- Backend: http://localhost:3001
- No Authentik needed — dev compose overlay sets `DEV_USER_ID=dev@localhost`

## Database

The SQLite database is created automatically on first run at `./dev-data/time-keeper.db`.

**Reset the database:**

```bash
rm -rf dev-data/
yarn workspace @time-keeper/backend dev   # migrations run again on startup
```

## Schema changes

After editing `packages/backend/src/db/schema.ts`, generate a new migration:

```bash
yarn workspace @time-keeper/backend db:generate
```

This creates a new SQL file in `packages/backend/drizzle/`. Commit it alongside the schema change. Migrations run automatically when the backend starts.

## Running tests

```bash
yarn workspace @time-keeper/shared test          # run once
yarn workspace @time-keeper/shared test:watch    # watch mode

yarn workspace @time-keeper/backend test         # settings route + validation tests

yarn workspace @time-keeper/frontend test        # theme utility tests
```

## Useful commands

```bash
yarn workspace @time-keeper/shared build         # compile shared package
yarn workspace @time-keeper/backend build        # compile backend to dist/
yarn workspace @time-keeper/frontend build       # Vite production build
```
