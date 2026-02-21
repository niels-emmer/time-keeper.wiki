# Architecture — Decisions

Short-form Architecture Decision Records (ADRs). These explain *why* things are the way they are.

---

## D-001: Drizzle ORM over Prisma

Drizzle + better-sqlite3 was chosen because:
- No binary query engine — simpler Docker builds, smaller images
- `better-sqlite3` is synchronous, matching SQLite's single-writer nature
- Schema is plain TypeScript — no separate `.prisma` DSL
- Migrations are plain SQL files (in `drizzle/`) — fully auditable

## D-002: shadcn/ui + Tailwind CSS v3

- shadcn/ui components are copied into the source tree — no dependency drift or breaking library upgrades
- Tailwind provides consistent spacing/color with no runtime CSS-in-JS overhead
- Radix UI primitives (underlying shadcn/ui) are fully accessible
- Tailwind v3 chosen over v4: v4 ecosystem still maturing at project start

## D-003 / D-007: No auth code in the application

Auth is enforced at the network/proxy level. The backend reads a single trusted HTTP header (`X-authentik-email`) set by the upstream proxy. Originally planned as an oauth2-proxy sidecar; changed to Authentik's embedded outpost because the target VPS already ran Authentik with NPM.

Benefits:
- Zero auth code to maintain or audit
- No OIDC client ID/secret in the codebase
- No additional Docker service

## D-004: `user_id` denormalised into every table

Every row in `categories`, `time_entries`, and `user_settings` has a `user_id TEXT` column. There is no `users` table:
- Authentik owns user creation/deletion — the app doesn't need to know
- Queries are simple `WHERE user_id = ?` filters
- No JOIN needed to enforce data ownership

## D-005: Active timer = `time_entries` row with `null` end_time

A running timer is a `time_entries` row where `end_time IS NULL`. Stopping = setting `end_time`. The one-active-timer constraint is enforced in the service layer, not the DB schema.

## D-006: @tanstack/react-query for all server state

React Query provides automatic cache invalidation (stop timer → invalidate summary), background refetching on focus, and `refetchInterval: 5000` for the active timer without manual polling code.

## D-008: @dnd-kit for drag-to-reorder categories

Works on both pointer (mouse) and touch (Android) via separate sensors. Fully accessible (keyboard-navigable, respects `prefers-reduced-motion`). Headless — no opinions on markup or styling. react-beautiful-dnd is unmaintained; @dnd-kit is its successor.

## D-009: Vitest for unit tests

Native ESM support — no Babel transforms needed. Vite-native (same toolchain as the frontend). API-compatible with Jest. Scoped to `@time-keeper/shared` (pure business logic) and `@time-keeper/backend` (settings validation).

## D-010: Per-user weekly goal in `user_settings` table

The 40 h weekly cap was previously hardcoded. Now stored per-user in `user_settings.weekly_goal_hours` (default 40), because:
- Different users on the same instance can have different goals
- The rounding algorithm is server-side — the cap must come from the same source of truth
- Consistent with the existing per-user pattern

## D-011: `SECURITY.md` is a living document

`SECURITY.md` must be updated after any session that adds dependencies, changes the API surface, auth flow, or data storage. This is enforced in `AGENTS.md`. A stale security document is worse than none — it gives visitors false confidence.

## D-012: Configurable rounding increment (30 or 60 min) in `user_settings`

The rounding increment (previously hardcoded to 60 min) is now stored per-user in `user_settings.rounding_increment_minutes` (integer NOT NULL DEFAULT 60). Valid values: 30 or 60 — enforced by Zod on `PUT /api/settings`.

Why the same table rather than a separate config:
- Per-user: different users may want different precision
- Server-authoritative: `computeRounding()` runs server-side; the increment must come from the same source as the weekly goal
- Consistent with D-010 (weeklyGoalHours)

`computeRounding()` accepts a fourth optional parameter `roundingIncrementMinutes` (default 60) so all existing tests continue to pass unchanged. The frontend exposes a "30 min / 60 min" toggle in Settings → Work week, immediately below the weekly goal slider.

## D-013: Global session-expiry detection in the frontend

When an Authentik session expires (e.g. overnight), all API calls return 401. Previously the PWA silently showed empty state with no indication the session had ended.

**Solution:** `api.ts` throws a dedicated `AuthError` (extends `Error`) on 401/403. A global React Query cache subscriber in `main.tsx` catches `AuthError` and sets a `sessionExpired` flag on an `AuthContext`. `App.tsx` renders a `SessionExpiredOverlay` — a full-screen panel with a "Log in again" button that triggers `window.location.href = '/'`.

Why a hard navigation: a client-side `navigate('/')` stays within the SPA and never reaches NPM/Authentik. `window.location.href = '/'` issues a real HTTP GET, which Authentik's forward-auth intercepts and redirects to the login page.

Why a full-screen overlay (not a toast): the app is completely unusable when unauthenticated; a dismissible toast would leave the user on an empty screen with no path forward.

React Query retry is suppressed for `AuthError` so the app stops re-fetching once the session is known to be gone. No new npm dependencies were introduced.

## D-014: Light / dark / system theme — client-side only, localStorage

The app shipped dark-only. A three-way preference (Light / Dark / Follow System) was added as a purely client-side feature (v0.10.0).

**Storage:** `localStorage['time-keeper-theme']` — values: `'light'` | `'dark'` | `'system'`. Default when absent: `'system'`.

**Mechanism:** Tailwind's `darkMode: ['class']` strategy. The `.dark` class is toggled on `<html>` by `applyTheme()` in `src/lib/theme.ts`. A `ThemeProvider` context wraps the app, tracking state and listening to the `prefers-color-scheme` media-query event so a System selection responds to OS changes live.

**Flash prevention:** A tiny inline `<script>` in `<head>` reads localStorage and conditionally adds `class="dark"` before the first paint — no flash of wrong theme even on hard reload.

**CSS variables:** `index.css` `:root` = light palette; `.dark` = original dark palette. All Tailwind / shadcn/ui colour tokens (`bg-background`, `text-muted-foreground`, etc.) resolve automatically.

**Why localStorage and not `user_settings`:**
- Theme is a device preference — the same user may want dark on phone, light on desktop
- No server round-trip needed; applied synchronously before first paint
- Server-side storage would require a `GET /api/settings` response before the correct theme could apply, causing a flash
