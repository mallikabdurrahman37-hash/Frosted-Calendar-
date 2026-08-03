# Frosted Calendar

A premium, glassmorphism-styled calendar that installs as a PWA and works fully offline.

## Files

- `index.html` — the entire app (structure + CSS + JS in one file)
- `manifest.json` — PWA manifest (install prompt, icon, theme color)
- `service-worker.js` — caches everything so the app runs with no internet connection
- `bg.png` — **you must add this** — the background photo/collage shown behind the glass
- `logo.png` — **you must add this** — square app icon used for install / home-screen / manifest

## Before you deploy

Drop your own `bg.png` and `logo.png` into this same folder (same file names, same location as `index.html`) — same as the calculator app. Nothing else needs to change.

## Deploying on GitHub Pages

1. Create a new GitHub repo (e.g. `frosted-calendar`).
2. Upload all 5 files (`index.html`, `manifest.json`, `service-worker.js`, `bg.png`, `logo.png`) to the repo root.
3. Go to **Settings → Pages**, set source to the `main` branch / root folder.
4. Open the published URL — Chrome/Edge/Safari will offer an install/"Add to Home Screen" prompt automatically.
5. After the first visit, the app is fully cached and keeps working offline.

## Features

- Full month grid (iOS-style: fixed 6-week grid, dimmed days from adjacent months, tapping one jumps to that month)
- Today is always highlighted with a solid accent circle; the day you've selected gets a subtle ring
- Small dot under any date that has an event
- Tap any date to open the events drawer for that day: add, view, and delete events (title, optional time, optional notes)
- Swipe left/right on the grid to move between months, or use the arrow buttons / "Today" pill
- All events are stored only in the device's `localStorage` — nothing is sent anywhere, and clearing the browser's site data clears it
- Light / dark theme toggle (sun/moon switch), persisted locally
- Glassmorphism UI: frosted panels, soft blur, rounded pill buttons — same visual language as Frosted Calculator
- Installable PWA that runs 100% offline once cached — no backend, no database, no external requests
