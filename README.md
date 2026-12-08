# ArrowLab — Per-Arrow Telemetry, Anomaly Detection & WA Scoring PWA

**ArrowLab** is a lightweight, offline-first Progressive Web App (PWA) designed as a shooting-line companion to **BarebowLab**. It tracks every numbered arrow shaft (`#1`–`#18+`) independently across training sessions to detect hardware anomalies, clearance issues, and shot-sequence fatigue before they become obvious on paper.

## Included Files
- `index.html` — Complete standalone single-file application (UI, canvas target renderer, statistical anomaly engines, combinatorial quiver optimizer, dark/off-white light theme toggle, and bilingual EN/DE localization).
- `manifest.webmanifest` — Web App Manifest enabling Android/iOS "Add to Home Screen" in fullscreen standalone mode.
- `sw.js` — Service Worker caching all assets locally for 100% offline operation at indoor and outdoor archery ranges.
- `icon-192.png` & `icon-512.png` — Home screen and splash screen app icons.

## GitHub Pages Deployment (3 Steps)
1. Upload all files from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `README.md`) to the root of your `main` branch on GitHub.
2. Open **Settings → Pages**, select **Deploy from a branch → `main` / `(root)`**, and click **Save**.
3. Open `https://<username>.github.io/ArrowLab/` on your phone and tap **Add to Home Screen** (or reload the installed PWA to pull the v2 update).

## BarebowLab URL Bridge
Launch ArrowLab directly from BarebowLab using query parameters to auto-import an arrow profile:
`https://<username>.github.io/ArrowLab/?name=Skylon+Bruxx+400&od=8.95&count=12&spine=400&point=135`
