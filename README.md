# Personal Dashboard

A single-page productivity dashboard combining a habit tracker, Pomodoro timer, and notes panel.

**Live link:** https://personal-dashboard-three-fawn.vercel.app/

## What it does

- **Habit tracker** — add habits, check them off per day, tracked by date rather than a single done/not-done flag
- **Pomodoro timer** — 25-minute countdown with start/stop toggle and reset
- **Notes** — a simple free-text notes panel

## Tech stack

- Plain HTML, CSS, and vanilla JavaScript — no framework, no build step
- Deployed on Vercel via GitHub auto-deploy

## Known limitation

This project was originally built and tested as a Claude Artifact, where a built-in `window.storage` API provides persistence (habits and notes survive a page reload). That storage API only exists inside Claude's Artifact sandbox — it is not a real browser API, so **this deployed version does not persist data across reloads**. The Pomodoro timer was never intended to persist, by design (resuming a countdown mid-session after a reload is poor UX), but the habit tracker and notes panel losing data here is a direct consequence of moving the code outside its original environment.

Fixing this properly means giving the app a real backend and database, rather than patching around it with `localStorage` (which only solves it per-browser, per-device). That's the planned next step, in Phase 3 of this learning roadmap, using FastAPI and SQLite.

## What I'd do differently

- Build persistence against a real backend from the start, if the intent was ever to deploy outside the Artifact sandbox
- Add a visible warning in the UI itself (not just the README) when storage isn't available, rather than failing silently
