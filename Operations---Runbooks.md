# Operations — Runbooks

Common break/fix procedures.

---

## RB-001: Timer stuck — can't start a new timer

**Symptom:** The app shows no active timer but starting one fails, or a category appears "active" when it isn't.

**Cause:** A `time_entries` row with `end_time IS NULL` exists but the UI is out of sync.

**Fix:**

```bash
# Find stuck entry
docker compose exec backend sqlite3 /data/time-keeper.db \
  "SELECT id, user_id, category_id, start_time FROM time_entries WHERE end_time IS NULL;"

# Stop it
docker compose exec backend sqlite3 /data/time-keeper.db \
  "UPDATE time_entries SET end_time = datetime('now') WHERE end_time IS NULL;"
```

Refresh the app.

---

## RB-002: Database locked (`SQLITE_BUSY`)

**Symptom:** Backend logs show `SQLITE_BUSY: database is locked`.

**Cause:** Another process (e.g. an open `sqlite3` CLI session) holds a write transaction. WAL mode allows concurrent reads but only one writer.

**Fix:** Exit any open `sqlite3` CLI sessions. Do not run manual SQL writes while the backend is running in production.

---

## RB-003: Authentik redirect loop after login

**Symptom:** Browser keeps cycling through the Authentik login page without reaching the app.

**Cause:** Mismatch between the Proxy Provider's **External host** and the domain NPM is serving.

**Fix:**
1. Authentik Admin → Applications → Providers → `time-keeper` → verify **External host** matches the domain exactly, including `https://` and no trailing slash
2. NPM proxy host domain must match the External host
3. Confirm the outpost was saved after adding the application (it reconfigures within seconds)
4. If this started after a domain change: update External host in Authentik, save, hard-refresh browser to clear the Authentik session cookie

---

## RB-004: PWA not showing updated version

**Symptom:** After a new deployment the app still shows old UI.

**Cause:** The service worker is serving a cached version.

**Fix — user side:** The service worker uses `autoUpdate`. The update applies on the next navigation a few minutes after opening the app.

**Fix — force update:**
- **Android Chrome:** ⋮ → Clear data → re-install
- **macOS Chrome:** `chrome://serviceworker-internals` → find the app → Unregister → reload
- **macOS Safari:** Develop menu → Empty Caches → reload (enable Develop via Settings → Advanced → Show features for web developers)

---

## RB-005: Backend not starting / migration failure

**Symptom:** Backend container exits immediately; logs show a migration error.

```bash
docker compose logs backend

# Check drizzle migration files
ls packages/backend/drizzle/

# Migrations are idempotent — try a restart
docker compose restart backend
```

**If the database is corrupted:**

```bash
docker compose stop backend
docker compose exec backend sqlite3 /data/time-keeper.db "PRAGMA integrity_check;"
# If corrupted, restore from backup — see [[Getting Started - Deployment#restore]]
```
