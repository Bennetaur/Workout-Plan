# Rep Ledger

A phone-friendly workout log for a three-day full-body dumbbell program, with kettlebell, walking and walk-jog conditioning days. It fills in every set's target weight and reps, moves weights up or down based on what you log, runs rest and interval timers, and tracks bodyweight.

## Use it on your phone

1. In this repository, go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick **main** and **/ (root)**, and save.
2. After a minute, the site is live at `https://<your-username>.github.io/rep-ledger/`.
3. Open that link in Safari (iPhone) or Chrome (Android) and add it to your home screen.

## Where your data lives

Everything you log is saved in that phone's browser, not on GitHub, so the repository can stay public without exposing your log. It doesn't sync between devices, and clearing the browser's website data or deleting the home-screen app erases it. Use **Guide → Copy backup** now and then and keep the text somewhere safe; **Restore backup** brings it back on any device.

After the first visit, the app works with no signal.

## Files

- `index.html` – the whole app
- `sw.js` – offline support
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` – home-screen name and icon
