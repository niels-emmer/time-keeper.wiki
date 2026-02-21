# API Reference

All endpoints (except `/api/health`) require the `X-authentik-email` header in production, set automatically by the Authentik outpost. In development, this is replaced by the `DEV_USER_ID` environment variable.

Base URL: `https://timekeeper.yourdomain.com/api` (production) or `http://localhost:3001/api` (direct backend access)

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
    "sortOrder": 0,
    "createdAt": "2026-02-18T09:00:00.000Z",
    "updatedAt": "2026-02-18T09:00:00.000Z"
  }
]
```

---

### `POST /api/categories`

Create a category. `sort_order` is auto-assigned (appended to end).

**Request body**
```json
{
  "name": "Development",
  "color": "#6366f1",
  "workdayCode": "DEV"
}
```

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
  "sortOrder": 2
}
```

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
