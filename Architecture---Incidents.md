# Architecture — Incidents

Root causes and learnings from past problems. Consulted before repeating the same fixes.

---

## INC-001: Backend crashes — `ERR_MODULE_NOT_FOUND` for shared package

**Symptom:** Container exited with `Cannot find module '/app/packages/shared/src/types/category.js'`

**Root cause:** The backend Dockerfile copied raw `.ts` source from `packages/shared/`. Node ESM cannot execute TypeScript. The shared package had no build step and its exports pointed at source files.

**Fix:** Added `tsc` build step to `shared`; updated exports to point at `dist/`; Dockerfiles now run `yarn workspace @time-keeper/shared build` before their own build.

**Learning:** Any workspace package consumed at runtime must be compiled to JS. `exports` in `package.json` must point at `dist/`, not `src/`.

---

## INC-002: Frontend Docker build — cannot resolve `@time-keeper/shared`

**Symptom:** `[vite] Failed to resolve entry for package "@time-keeper/shared"` during Docker build.

**Root cause:** `shared/dist/` is gitignored and not present in the Docker build context. Vite tried to resolve the package during build but the compiled output didn't exist.

**Fix:** Both Dockerfiles now explicitly run `yarn workspace @time-keeper/shared build` before their own build step.

**Learning:** `dist/` must be generated inside the Docker build — never assume it's present from the local workspace.

---

## INC-003: nginx `host not found in upstream "backend"` on startup

**Symptom:** Frontend container started then immediately exited with the DNS error.

**Root cause:** nginx resolves `proxy_pass` hostnames at startup. Docker's internal DNS had no `backend` entry at that moment.

**Fix:** Added `resolver 127.0.0.11 valid=30s;` (Docker's embedded DNS) to `nginx.conf`; changed `proxy_pass` to use a variable so DNS resolves per-request.

**Learning:** Always use the variable pattern for `proxy_pass` in Docker nginx configs. Static hostnames resolve once at startup and fail if the upstream isn't ready.

---

## INC-004: express-rate-limit `ERR_ERL_UNEXPECTED_X_FORWARDED_FOR`

**Symptom:** All API requests returned 500 with the above error in backend logs.

**Root cause:** `express-rate-limit` detected an `X-Forwarded-For` header but Express wasn't configured to trust the proxy chain. Without `trust proxy`, Express treats it as potentially spoofed.

**Fix:** Added `app.set('trust proxy', 1)` as the first line of `createApp()`.

**Learning:** Any Express app behind a reverse proxy must set `trust proxy`. Add it before mounting any middleware that reads forwarded headers.

---

## INC-005: 401 despite successful Authentik login

**Symptom:** Login succeeded and redirected back, but every API call returned 401.

**Root cause:** Auth middleware read `X-Forwarded-Email` (oauth2-proxy convention). Authentik's embedded outpost sets `X-authentik-email` — a different header name.

**Fix:** Changed auth middleware to read `req.headers['x-authentik-email']`; updated `nginx.conf` to forward `X-authentik-*` headers.

**Learning:** Authentik's **embedded outpost** sets `X-authentik-*`. The **standalone outpost** and generic oauth2-proxy set `X-Forwarded-*`. Always verify which outpost type is in use.

---

## INC-006: 502 Bad Gateway — NPM can't reach frontend via LAN IP

**Symptom:** App returned 502. `curl http://127.0.0.1:38521` worked from the host. NPM (running in Docker) couldn't connect.

**Root cause:** Port was bound to `127.0.0.1:38521` (loopback only). NPM reaches services via the server's LAN IP, which is not the loopback address.

**Fix:** Changed port binding to `"38521:80"` (all interfaces) in `docker-compose.yml`. Updated NPM proxy host to use the LAN IP.

**Learning:** When NPM runs in Docker and accesses services by LAN IP, bind with `"PORT:PORT"` not `"127.0.0.1:PORT:PORT"`.
