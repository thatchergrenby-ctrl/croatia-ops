# Croatia Ops

A personal mission-control web app for the June 2026 Croatia trip.
Installable to the iPhone home screen, works offline, saves checklist progress per device.

## Files
- `index.html` — the entire app (HTML, CSS, JS in one file)
- `manifest.json` — makes it installable with a custom app icon
- `sw.js` — service worker, caches everything for offline use

## Deploy with Vercel (recommended)
1. Push this folder to a GitHub repo (see below), then go to vercel.com → **Add New → Project → Import** the repo → **Deploy**. No settings to change.
2. Vercel gives you a URL like `croatia-ops.vercel.app`. Share that link.

## Push to GitHub from a laptop
```bash
cd croatia-ops
git init
git add .
git commit -m "Croatia Ops v1"
git branch -M main
git remote add origin https://github.com/<your-username>/croatia.git
git push -u origin main
```

## Install on iPhone
Open the live URL in **Safari** → Share button → **Add to Home Screen**.
It installs with the Croatian-flag icon, opens full-screen, works offline, and remembers your checkmarks.

## Notes
- Checklist progress is saved per device (your phone and Allie's phone keep separate progress — by design).
- Live Split weather needs a connection; everything else works offline.
