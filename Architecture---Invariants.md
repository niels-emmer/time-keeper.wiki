# Architecture — Invariants

Rules that must never be broken. Check these before making architectural changes.

---

## I-001: Auth is Authentik's responsibility

The backend **never** validates JWT tokens, imports a JWT library, or contacts Authentik directly. It only reads the `X-authentik-email` header that Authentik's outpost sets.

## I-002: Missing auth header = 401 in production

If `X-authentik-email` is absent and `NODE_ENV=production`, the auth middleware must return 401. No fallback user exists in production. The `DEV_USER_ID` fallback is only active when `NODE_ENV !== 'production'`.

## I-003: One active timer per user

A user can have at most one `time_entries` row with `end_time IS NULL`. `startTimer()` auto-stops any running timer before creating a new one.

## I-004: All times stored in UTC ISO 8601

`start_time` and `end_time` are stored as UTC ISO 8601 strings (e.g. `"2026-02-18T09:30:00.000Z"`). Never store local time. The frontend converts to local time for display only.

## I-005: The SQLite file is the only stateful resource

All application state lives in a single SQLite file. No cache, no session store, no other persistence. Backup = copy the file.

## I-006: Rounding never exceeds the user's weekly goal

`computeRounding()` must never produce `weekMinutesSoFar + dayRoundedTotal > weeklyGoalMinutes`. The cap comes from `user_settings.weekly_goal_hours` (default 40 h). Do not bypass or hardcode 2400.

The rounding increment (30 or 60 min) is also read from `user_settings.rounding_increment_minutes` (default 60) and passed to `computeRounding()` as its fourth argument. Do not hardcode 60.

## I-007: nginx must forward the auth headers

`packages/frontend/nginx.conf` must pass these headers from the Authentik outpost to the backend:

```nginx
proxy_set_header X-authentik-email    $http_x_authentik_email;
proxy_set_header X-authentik-username $http_x_authentik_username;
proxy_set_header X-authentik-uid      $http_x_authentik_uid;
```

Authentik's **embedded outpost** uses `X-authentik-*` headers — not `X-Forwarded-*`.

## I-008: No users table

Authentik owns user management. User identity is a plain `user_id TEXT` column in `categories`, `time_entries`, `user_settings`, and `api_tokens`. Deactivating a user in Authentik locks them out via the browser path; Bearer tokens they hold must be revoked separately.

## I-009: Token management endpoints require Authentik-header auth

`GET /api/tokens`, `POST /api/tokens`, and `DELETE /api/tokens/:id` must only be reachable when `req.authMethod === 'header'` (authenticated via the `X-authentik-email` header set by the Authentik outpost). A request authenticated with a Bearer token must receive `403 Forbidden`. This is enforced by the `requireHeaderAuth` middleware.

**Why:** prevents a compromised token from creating additional tokens (privilege escalation), listing existing tokens (information disclosure), or locking out the user by revoking all tokens.

## I-001 / I-002 amendment: Bearer token path

I-001 and I-002 remain fully in force for the browser/PWA path and all token management endpoints. The amendment for native clients:

- The backend also accepts `Authorization: Bearer <token>` for regular API endpoints. This is an intentional second auth path — not a security bypass.
- If an `Authorization: Bearer` header is present but the token is not found or is expired, the request is rejected with 401 and does not fall through to the `X-authentik-email` header check.
