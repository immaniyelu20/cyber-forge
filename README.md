# Cyber-Forge: Rogue Core — 30-Sector Edition

A minimalist, offline-ready HTML5 Canvas action roguelike. No server-side code or build step is required.

## Files
- `index.html` — complete 30-sector game
- `manifest.webmanifest` — installable PWA metadata
- `cyber-forge-icon.svg` — app icon
- `service-worker.js` — offline caching (`cyber-forge-v3`)
- `README.md` — setup and deployment notes

## What's New in the 30-Sector Upgrade
- **30-Sector Campaign across 10 Zone Themes** (3 sectors per zone):
  1. The Foundry (S01–03) — Boss: *Forge Warden*
  2. Glass Trench (S04–06) — Boss: *Prism Sentinel*
  3. Void Array (S07–09) — Boss: *Array Overmind*
  4. Frost Engine (S10–12) — Boss: *Cryo Core*
  5. Ember Vault (S13–15) — Boss: *Cinder Arbiter*
  6. Night Circuit (S16–18) — Boss: *Pulse Sovereign*
  7. Static Spire (S19–21) — Boss: *Arc Conductor*
  8. Shadow Relay (S22–24) — Boss: *Relay Phantom*
  9. Crimson Reactor (S25–27) — Boss: *Reactor Titan*
  10. Obsidian Gate (S28–30) — Final Boss: *Omega Core*
- **Expanded Enemy Roster** introduced progressively:
  - **Hunter** & **Sentry** (from Sector 1)
  - **Striker** (fast dashing flanker, from Sector 4)
  - **Lancer** (telegraphed rail sniper, from Sector 10)
  - **Bulwark** (armored dual-shot tank, from Sector 16)
- **Scaling Boss Battles & Top Boss Health Bar**: unique named boss every 3rd sector with escalating bullet patterns (homing fans, radial rings, speed surges).
- **3-Phase Final Boss (Sector 30 — Omega Core)**: rotating bastion with radial bursts, escort summons (Phase II), and crimson overdrive (Phase III).
- **Upgrades & Balance**: keeps all 7 upgrades while letting `Split Salvo` scale up to a 5-shot spread and filtering capped upgrades out of the deck. Boss clears grant +25 bonus hull.
- **Minimal UI Polish**: reduced neon glow, crisp progress bar (`SECTOR XX / 30`), clickable title-screen difficulty/sound toggles, on-screen pause button, restart/main menu pause options, and a full Sector 30 **Campaign Complete** screen with celebratory particles and cooldown protection.
- **Preserved Records**: keeps all existing `localStorage` keys intact (`cyberForgeBestSector`, `cyberForgeRuns`, `cyberForgeBestScore`, `cyberForgeDifficulty`, `cyberForgeSound`) and adds total kills and victories tracking.

## Controls
- Move: `WASD` or Arrow keys (or touch joystick)
- Fire: hold mouse button, `Space`, or touch `FIRE` button
- Pause / resume: `P`, `Escape`, or top-right pause button
- Toggle sound: `M` (or title/pause toggle)
- Cycle difficulty: `D` on the title or pause screen (or click toggle)
- Upgrades: click/tap a card or press `1`, `2`, or `3`

## Run Locally
For PWA install and service-worker offline caching, serve over `localhost` or HTTPS:
```powershell
py -m http.server 8000
```
Then open `http://localhost:8000`.

## Deploy to GitHub Pages
1. Open your `cyber-forge` GitHub repository.
2. Upload all 5 files (`index.html`, `manifest.webmanifest`, `cyber-forge-icon.svg`, `service-worker.js`, `README.md`) directly into the repository root, replacing existing files.
3. Commit changes. If Pages is already enabled on `main` / `/ (root)`, GitHub will redeploy automatically within a couple of minutes.
4. Hard-refresh (`Ctrl+Shift+R`) after deployment so the browser activates `cyber-forge-v3`.
