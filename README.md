# Habit Tracker: frontend

A React PWA for the Habit Tracker. Sign in, track build and break habits, and
see your streaks, your stats and any contract penalties you owe. Data is stored
on the Laravel API in the backend repo, so it syncs across devices.

## Features

- **Today**: a checklist of the habits scheduled for today. Tap a build habit to
  complete it. Tap a break habit to log a slip, which asks you to confirm first.
- **Owed**: missed days that are still unpaid, from the habits with a contract.
  Mark a penalty paid, or pay back yesterday's missed habit.
- **Ledger**: every habit against the last 28 days. Tap any scheduled cell, past
  or present, to toggle it. Use it to backfill a day you forgot to log.
- **Stats**: a 7-day chart of completions and slips, plus the current streak,
  best streak and 30-day rate for each habit.
- **Habit form**: build or break type, identity, stack after another habit, days
  of the week, cue and replacement for break habits, consequence and witness, and
  a reminder time.
- **Reminders**: optional per-habit reminders with browser notifications. These
  fire only while the app or tab is open, because browsers don't allow background
  wake-ups without a push server.
- **Installable**: a web app manifest and service worker, so it can be added to
  the home screen. The app shell works offline after the first load. Data needs
  the API.

## Requirements

- Node.js 20 or newer
- The backend API running. See the backend README for setup.

## Run it locally

```bash
npm install
cp .env.example .env     # optional, the default points at http://localhost:8000/api
npm run dev
```

Start the backend with `php artisan serve` in the backend repo, then open the
URL that `npm run dev` prints (usually http://localhost:5173).

The backend allows the origins in its `FRONTEND_URLS` setting. If you run the
frontend on another port, add that origin there.

## Scripts

| Command | What it does |
|---------|--------------|
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check, then build to `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Run oxlint |
| `npm test` | Run the unit tests (vitest) |

## Configuration

| Variable | Default | Purpose |
|----------|---------|---------|
| `VITE_API_URL` | `http://localhost:8000/api` | Base URL of the Laravel API |

## Deploy

`dist/` is a static site. Host it anywhere that serves over HTTPS, for example
Netlify or Vercel:

```bash
npm run build
npx netlify deploy --prod --dir=dist
```

Set `VITE_API_URL` to the deployed API before building, and add the deployed
frontend's URL to the backend's `FRONTEND_URLS`. Once it is served over HTTPS,
you can add it to your phone's home screen.

## Project structure

```
src/
  types.ts                  domain types (Habit, CompletionLog)
  lib/
    api.ts                  fetch wrapper, bearer token, ApiError
    dates.ts                date keys and weekday scheduling
    streaks.ts              streak and completion-rate maths (tested)
    debt.ts                 owed penalties derived from the log (tested)
    notifications.ts        browser notification helpers
  hooks/
    useAuth.ts              login, register, logout, session restore
    useHabits.ts            habit state, API calls, optimistic updates, reminders
  components/
    AuthScreen, Header, TodayList, LedgerGrid, StatsPanel, HabitForm, TabBar
  App.tsx                   auth gate and tabs
```

## Where the data lives

`useHabits` is the one place that talks to the API. Changes are applied to the
screen straight away and rolled back if the server rejects them, and the reason
is shown in an alert. Habit history is loaded for the last 400 days, so older
days don't show up in the ledger or the streaks.
