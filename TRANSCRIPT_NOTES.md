# Session notes — Curling Clash build

Build session: 2026-12-31 (Asia/Ho_Chi_Minh), agent-authored code.

## Turns / decisions
1. Checked environment: Node v24 present, no browser preinstalled.
2. Designed single-file Canvas game: horizontal top-down sheet, hack left,
   house right; physics = friction deceleration, spin-induced lateral
   (curl) acceleration growing as the stone slows, equal-mass elastic
   collisions with restitution, hog-line and out-of-play removal.
3. Implemented full match flow: alternating throws, 4 stones/team/end,
   configurable 2–10 ends, hammer rules (loser gets hammer, blank keeps),
   closest-to-button scoring, scoreboard UI, AI (draw / guard / takeout),
   sweeping (reduced friction + straighter curl, visible trail),
   WebAudio synthesized sound, keyboard + mouse controls.
4. Wrote `main.ts` (Node stdlib only; copies game/ + screenshots/,
   `buildDossier` from `vendor/makefun-game.ts`), MIT `LICENSE`,
   `vendor/README.md` placeholder, project `README.md`.
5. Verified locally: served with `python3 -m http.server`, page returned
   HTTP 200 (14,771 bytes, well under 1 MiB), zero external requests
   (no external URLs in the file).
6. Screenshots: installed headless Chromium via Playwright, drove the
   real game through its `window.__curling` demo hooks to stage aim /
   sweep / house / scoreboard scenes, captured 1280×720 PNGs.
   (Update this line if capture method changes.)

## Run record
- `python3 -m http.server 8931` + `curl http://localhost:8931/game/index.html`
  → `200 14771`
- Screenshot script: `shots.mjs` (Playwright, headless Chromium)

## Round 2 — visual & feel polish (2026-12-31)
Renamed the game to the original "Frost & Stone Curling" (Frost Cup).
Physics, rules, AI and controls unchanged; rendering/audio layer rewritten:
1. Ice: pre-rendered pebbled texture, skate scratches, arena-light sheen
   bands, radial-shaded house rings, labelled hog/tee/back lines, hack.
2. Stones: granite body with speckle, coloured striking band with
   highlight, soft contact shadow, 3D handle (posts + grip) that visibly
   rotates with spin; motion ghost at speed.
3. Animation: sweeping brooms oscillating in front of the stone with ice
   chips, warm swept trail vs cool slide trail, collision sparks + screen
   shake, delivery puff, scoring-stone pulse + gold particles, animated
   banners (end start / hogged / end scored / match result).
4. Scoreboard: per-end grid (YOU/AI rows, current end highlighted),
   totals, hammer icon, remaining-stone mini icons, turn indicator.
5. Venue: crowd banks, original ad boards (Frost Cup, Glacier Cola,
   Nordic Air, Polar Bank, Iceworks), title screen with big stones.
6. Feel: dotted curl-arc aim preview with predicted resting ring, power
   meter with GUARD/DRAW/TAKEOUT weight zones, layered WebAudio
   (slide noise tracking speed, sweep noise, granite click + thock,
   scoring chime arpeggio).
Screenshots re-captured as JPEG (PNG exceeded 256 KiB with the textured
ice): 01-aim.jpg (cover: sheet, house, both teams, swept trail, aim arc,
power meter, scoreboard), 02-sweep.jpg, 03-house.jpg, 04-title.jpg —
1280x860, 90-117 KiB each, visually verified.
