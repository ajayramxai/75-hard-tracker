# 75 Hard Tracker

A clean, mobile-first tracker for the 75 Hard challenge: the 7 daily tasks, a 75-day calendar, streaks, water and
reading counters, progress photos and a weight chart. Sign in with Google or a magic link and your progress syncs
across your phone and laptop. Installs to the home screen and works offline.

**[▶ Open the live app](https://ajayramxai.github.io/75-hard-tracker/)**

<p>
  <img src="docs/screenshots/dashboard.png" width="560" alt="Today's dashboard (sample data)">
  <img src="docs/screenshots/sign-in.png" width="300" alt="Sign-in screen">
</p>

## Features

- **Today's dashboard**: day X / 75, progress bar, tasks done today, current streak, days complete
- **The 7 daily tasks** as cards: water (3.785 L counter), two workouts incl. one outdoors, 10 pages of reading, diet, no cheat meal, progress photo
- **75-day calendar** with a detail view for any day
- **Weight log and chart**, notes per day
- **Progress photos** stored on the device
- **Accounts and sync**: Google sign-in or email magic link (Supabase Auth); each user's state is synced to Postgres with row-level security
- **PWA**: installable on iPhone and Android, offline support through a service worker

## Tech stack

`HTML` · `CSS` · `JavaScript` (no framework, one file) · `Supabase` (Auth + Postgres + RLS) · `Service worker` · `GitHub Pages` (deployed by GitHub Actions)

## How it works

- **Local first.** Every change saves to `localStorage` straight away, so the app is instant and works offline.
- **Then synced.** A short debounce pushes the state to Supabase; on load the newer of local and cloud wins, which keeps
  two devices in step without overwriting fresh progress.
- **Private per user.** `supabase-schema.sql` creates one row per user, and row-level security lets each person read and
  write only their own row. The key in the page is Supabase's public (anon) key, which is safe to ship because of these policies.
- **Photos stay on the device** (IndexedDB) to keep the database small.

## Run it yourself

1. Create a free Supabase project and run `supabase-schema.sql` in its SQL editor.
2. Turn on Google and/or Email auth in Supabase and add your site URL as a redirect.
3. Put your project URL and anon key in `index.html` (`SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`).
4. Serve the folder (`python3 -m http.server`) or push to GitHub with Pages enabled; the included workflow deploys it.

## Licence

MIT
