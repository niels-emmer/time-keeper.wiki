# API Reference

All endpoints (except `/api/health`) require authentication. Two auth mechanisms are supported:

| Mechanism | How | Used by |
|---|---|---|
| Authentik header | `X-authentik-email: you@example.com` (set by the outpost) | Browser / PWA |
| Bearer token | `Authorization: Bearer <token>` | Native macOS app, scripts |

In development, both are bypassed and identity comes from the `DEV_USER_ID` environment variable.

Token management endpoints (`/api/tokens`) only accept Authentik-header auth — a Bearer token cannot create or revoke tokens.

Base URL: `https://timekeeper.yourdomain.com/api` (browser path) or `https://api.yourdomain.com/api` (native/token path, bypasses forward auth) or `http://localhost:3001/api` (direct dev access)

---

## Health

### `GET /api/health`

No auth required. Used by Docker healthcheck.

**Response**
```json
{ "status": "ok", "version": "<current-git-tag>" }
```

---

## Info

### `GET /api/info`

Returns app version and the authenticated user's identity.

**Response**
```json
{
  "version": "v0.10.0",
  "repoUrl": "https://github.com/niels-emmer/time-keeper",
  "user": "you@example.com"
}
```

---

## Settings

### `GET /api/settings`

Returns the authenticated user's settings. Creates a default row on first call (goal: 40 h, increment: 60 min).

**Response**
```json
{
  "weeklyGoalHours": 40,
  "roundingIncrementMinutes": 60
}
```

---

### `PUT /api/settings`

Update both the weekly goal and the rounding increment in a single call. Both fields are required.

| Field | Type | Valid values |
|-------|------|-------------|
| `weeklyGoalHours` | integer | 0–40 |
| `roundingIncrementMinutes` | integer | 30 or 60 |

**Request body**
```json
{
  "weeklyGoalHours": 35,
  "roundingIncrementMinutes": 30
}
```

**Response**
```json
{
  "weeklyGoalHours": 35,
  "roundingIncrementMinutes": 30
}
```

**Errors:** 400 if `weeklyGoalHours` is outside 0–40 or not an integer; 400 if `roundingIncrementMinutes` is not 30 or 60.

---

## Categories

### `GET /api/categories`

List the user's categories, ordered by `sort_order ASC`.

**Response**
```json
[
  {
    "id": 1,
    "userId": "you@example.com",
    "name": "Development",
    "color": "#6366f1",
    "workdayCode": "DEV",
    "billable": true,
    "sortOrder": 0,
    "targetCadence": "monthly",
    "targetMinutes": 9600,
    "targetStartedAt": null,
    "createdAt": "2026-02-18T09:00:00.000Z",
    "updatedAt": "2026-02-18T09:00:00.000Z"
  }
]
```

`targetCadence` is one of `"monthly"`, `"weekly"`, `"one_time"`, or `null`. `targetMinutes` and `targetStartedAt` are `null` when no target is set. `targetStartedAt` is only used for `one_time` targets.

---

### `POST /api/categories`

Create a category. `sort_order` is auto-assigned (appended to end).

**Request body**
```json
{
  "name": "Development",
  "color": "#6366f1",
  "workdayCode": "DEV",
  "billable": true,
  "targetCadence": "monthly",
  "targetMinutes": 9600
}
```

`billable`, `workdayCode`, `targetCadence`, and `targetMinutes` are all optional. `targetCadence` and `targetMinutes` must be set together (both or neither).

**Response:** 201 with the created category object.

---

### `PUT /api/categories/:id`

Update a category.

**Request body** (all fields optional)
```json
{
  "name": "Dev",
  "color": "#8b5cf6",
  "workdayCode": null,
  "billable": false,
  "sortOrder": 2,
  "targetCadence": null,
  "targetMinutes": null
}
```

Set `targetCadence` and `targetMinutes` to `null` together to clear the target.

**Response:** Updated category object. 404 if not found.

---

### `DELETE /api/categories/:id`

Delete a category.

**Response:** 204 No Content. 404 if not found.

---

### `PATCH /api/categories/reorder`

Bulk-update `sort_order` for multiple categories in one transaction.

**Request body**
```json
[
  { "id": 1, "sortOrder": 0 },
  { "id": 3, "sortOrder": 1 },
  { "id": 2, "sortOrder": 2 }
]
```

**Response:** 204 No Content.

---

## Timer

### `GET /api/timer`

Get the current timer status.

**Response (no active timer)**
```json
{ "active": false }
```

**Response (timer running)**
```json
{
  "active": true,
  "entry": {
    "id": 42,
    "categoryId": 1,
    "startTime": "2026-02-20T08:30:00.000Z",
    "endTime": null
  }
}
```

---

### `POST /api/timer/start`

Start a timer. Auto-stops any currently running timer first.

**Request body**
```json
{ "categoryId": 1 }
```

**Response:** The new `time_entries` row.

---

### `POST /api/timer/stop`

Stop the active timer.

**Response:** The updated `time_entries` row with `endTime` set.

---

## Entries

### `GET /api/entries?date=YYYY-MM-DD`

List entries for a specific date.

### `GET /api/entries?week=YYYY-WNN`

List entries for an ISO week (e.g. `?week=2026-W08`).

---

### `POST /api/entries`

Create a time entry manually (backfill). Both `startTime` and `endTime` are required; an open-ended entry cannot be created this way (use `POST /api/timer/start` instead).

**Request body**
```json
{
  "categoryId": 1,
  "startTime": "2026-02-20T09:00:00.000Z",
  "endTime":   "2026-02-20T11:30:00.000Z"
}
```

**Response:** 201 with the created entry object.

---

### `PATCH /api/entries/:id`

Update a time entry (e.g. correct start/end time).

**Request body** (partial)
```json
{
  "startTime": "2026-02-20T08:15:00.000Z",
  "endTime":   "2026-02-20T10:00:00.000Z"
}
```

**Response:** Updated entry object.

---

### `DELETE /api/entries/:id`

Delete a time entry.

**Response:** 204 No Content.

---

## Summary

### `GET /api/summary/weekly`

Get the weekly summary. Defaults to the current ISO week.

**Query params:** `?week=YYYY-WNN` (optional)

**Response**
```json
{
  "week": "2026-W08",
  "totalMinutes": 1410,
  "goalMinutes": 2400,
  "days": [
    {
      "date": "2026-02-16",
      "totalMinutes": 300,
      "goalMinutes": 480,
      "categories": [
        {
          "categoryId": 1,
          "name": "Development",
          "color": "#6366f1",
          "workdayCode": "DEV",
          "minutes": 300,
          "roundedHours": 5.0
        }
      ]
    }
  ]
}
```

`goalMinutes` reflects the user's configured weekly goal from `user_settings`.

---

### `POST /api/summary/round`

Apply end-of-day rounding for a single date. Idempotent — already-rounded entries are skipped. Uses the user's configured rounding increment (30 or 60 min) and weekly goal cap from `user_settings`.

**Request body**
```json
{ "date": "2026-02-20" }
```

**Response**
```json
{
  "date": "2026-02-20",
  "roundingApplied": true,
  "weekWouldExceed": false,
  "adjustedEntries": [
    { "entryId": 42, "oldMinutes": 47, "newMinutes": 60 }
  ]
}
```

### `POST /api/summary/round-week`

Apply rounding to all 7 days of an ISO week in one call. Processes each day in order (Mon → Sun); already-rounded entries are skipped (idempotent). The weekly goal cap is respected cumulatively across the week.

**Request body**
```json
{ "week": "2026-W08" }
```

**Response**
```json
{
  "week": "2026-W08",
  "results": [
    { "date": "2026-02-16", "roundingApplied": false, "weekWouldExceed": false, "adjustedEntries": [] },
    { "date": "2026-02-17", "roundingApplied": true,  "weekWouldExceed": false, "adjustedEntries": [{ "entryId": 5, "oldMinutes": 47, "newMinutes": 60 }] }
  ]
}
```

---

### `GET /api/summary/monthly`

Get the monthly summary. Defaults to the current calendar month.

**Query params:** `?month=YYYY-MM` (optional)

**Response** — per-category breakdown with target tracking and billable grouping.

---

### `PATCH /api/summary/adjust-cell`

Set the total tracked minutes for a specific category on a specific date. Used by the weekly table's inline cell editor. Idempotent with respect to the resulting total.

- If `minutes` is 0, all entries for that day/category are deleted.
- If no entries exist for that day/category, a single synthetic entry is created anchored at 09:00 UTC.
- If entries exist, the last entry's `endTime` is adjusted so the total matches `minutes` (earlier entries are not modified).

**Request body**
```json
{
  "date":       "2026-02-20",
  "categoryId": 1,
  "minutes":    120
}
```

**Response:** 204 No Content.

---

## Personal access tokens

These endpoints require Authentik-header auth (`X-authentik-email`). A Bearer token cannot create, list, or revoke tokens (see [[Architecture - Invariants]] I-009).

### `GET /api/tokens`

List all tokens for the current user. The token hash is never exposed.

**Response**
```json
[
  {
    "id": 1,
    "label": "macOS app",
    "createdAt": "2026-04-07T10:00:00.000Z",
    "lastUsedAt": "2026-05-01T08:00:00.000Z",
    "expiresAt":  "2027-04-07T10:00:00.000Z"
  }
]
```

---

### `POST /api/tokens`

Create a new personal access token. The raw token is returned **once** and is never stored — save it immediately.

**Request body**
```json
{ "label": "macOS app" }
```

**Response:** 201
```json
{
  "id": 1,
  "label": "macOS app",
  "createdAt": "2026-04-07T10:00:00.000Z",
  "expiresAt":  "2027-04-07T10:00:00.000Z",
  "token": "Abc123…"
}
```

Tokens expire one year after creation. The `token` field is present only in this response.

---

### `DELETE /api/tokens/:id`

Revoke a token.

**Response:** 204 No Content. 404 if not found or not owned by the authenticated user.
