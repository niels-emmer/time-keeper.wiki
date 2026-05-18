# Time Keeper Wiki

A self-hosted personal work-timer PWA. Track time against named categories, view weekly summaries, and copy them into Workday (or any time registration tool) with one click. Runs on Docker behind Authentik.

> ⚠️ **This project is AI-generated.** All code was written by [Pi](https://pi.ai) (Inflection AI), [Claude Code](https://claude.ai/claude-code) (Anthropic), and GPT-5.4 (OpenAI), directed by the author. It has not been pentested or independently audited. See [[Security]] before self-hosting.

## Quick links

| I want to… | Go to |
|------------|-------|
| Run it locally | [[Getting Started - Local Development]] |
| Deploy to a VPS | [[Getting Started - Deployment]] |
| Set up Authentik + NPM | [[Integration - Authentication]] |
| Understand the Docker setup | [[Integration - Docker]] |
| Install it as a PWA | [[Integration - PWA]] |
| Fix something that's broken | [[Operations - Runbooks]] |
| Read the API reference | [[API Reference]] |
| Understand design decisions | [[Architecture - Decisions]] |
| Check security posture | [[Security]] |
| Set up the macOS status bar app | [[Integration - PWA]] |

## What it does

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/niels-emmer/time-keeper/main/docs/screenshots/track.png" width="220" alt="Track tab"/><br/><sub><b>Track</b> — tap a category to start</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/niels-emmer/time-keeper/main/docs/screenshots/weekly.png" width="220" alt="Weekly tab"/><br/><sub><b>Weekly</b> — hours by category × day</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/niels-emmer/time-keeper/main/docs/screenshots/monthly.png" width="220" alt="Monthly tab"/><br/><sub><b>Monthly</b> — projected vs actual + billable breakdown</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/niels-emmer/time-keeper/main/docs/screenshots/settings.png" width="220" alt="Settings tab"/><br/><sub><b>Settings</b> — categories &amp; weekly goal</sub></td>
  </tr>
</table>

- **Track tab** — tap a category to start timing; starting another auto-stops the previous one; supports search, pinned categories, and a recent-category section for fast switching
- **Weekly tab** — hours per category per day; click any cell to edit hours inline (totals update live as you type); open day logs to inspect, edit, delete, or backfill entries; CSV / plain-text / compact handoff export; round-week button
- **Monthly tab** — month navigation, per-category targets, status chips, projected vs actual comparison, pace guidance, and billable vs non-billable breakdown
- **Settings tab** — manage categories (name, colour, Workday code, billable flag, optional target hours); set your weekly hour goal (0–40 h) and rounding increment (30 or 60 min); choose Light / Dark / System theme; manage personal access tokens for the native app
- **macOS status bar app** — native Flutter app lives in the menu bar; icon shows active timer colour and elapsed time; click to open a panel with full Track / Weekly / Settings functionality

## Tech stack

| Layer | Choice |
|-------|--------|
| Frontend | React 18 + Vite + Tailwind CSS + shadcn/ui |
| Backend | Node.js 22 + Express + Drizzle ORM |
| Database | SQLite (better-sqlite3, WAL mode) |
| Auth | Authentik embedded outpost via Nginx Proxy Manager forward auth |
| Container | Docker Compose |

## Multi-user

The app is multi-user capable out of the box. Each user's data is fully isolated by the email address Authentik provides in the `X-authentik-email` header. No configuration required — just add users to your Authentik application.
