# Frost & Stone Curling 🥌 — Frost Cup

A complete, original top-down curling game in a single static HTML file.
Desktop browser, keyboard + mouse, fully offline, zero network requests,
no build step.

## Play

Open `game/index.html` in any desktop browser (or serve the folder).

- **Aim:** mouse / ← →
- **Curl:** Q (in-turn) / E (out-turn) — the stone curves as it slows
- **Deliver:** hold Space (or mouse button) to charge power, release
- **Sweep:** hold S / mouse button while your stone slides — less friction,
  straighter line, stone runs farther (sweep trail shown on the ice)

## Rules implemented

- Alternating throws, 4 stones per team per end, 2/4/6/8/10 ends (default 6)
- Hammer (last-stone advantage): loser of an end gets hammer next end;
  blank end keeps hammer with the same team
- Only the team closest to the button scores, 1 point per stone closer
  than the opponent's best
- Takeouts and guards via real stone-to-stone collision physics
- Stone stopping short of the far hog line (untouched) is removed;
  stones leaving the sheet / passing the back line are out
- AI opponent: draws to the button, guards a shot stone, attempts takeouts
- Scoreboard with end, hammer, stones left and per-end scores
- WebAudio-synthesized sounds (delivery, collisions, end result)

## Layout

- `game/index.html` — the whole game (Canvas 2D, no assets)
- `screenshots/` — gameplay screenshots
- `main.ts` — Node 22 (stdlib only) entry builder; copies `game/` and
  `screenshots/` to the output dir and writes `dossier.json`
- `vendor/` — put the official `makefun-game.ts` toolkit file here
  (see `vendor/README.md`)
- `LICENSE` — MIT

## make.fun

Entry for [Make the best curling game](https://make.fun/bounty/best-curling-game-20261228-2125) on make.fun.

![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/xjd134-sketch/frost-stone-curling/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/xjd134-sketch/frost-stone-curling/reward.svg)
