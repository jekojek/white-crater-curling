# White Crater Curling — 5 Arenas, 14 Charms, 12 Last-Stone Puzzles, Sweep & Hammer

[![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/jekojek/white-crater-curling/rank.svg)](https://make.fun/c/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/jekojek/white-crater-curling/reward.svg)](https://make.fun/c/best-curling-game-20261228-2125)

Curling on the frozen crater lakes of the Indonesian archipelago: aim with the
mouse, hold to charge, release to deliver — then hold again to **sweep** your
red stone home while the brush trail polishes the ice behind it.

## How to play
- **Move mouse** — aim (dotted preview + ghost stone show the curling line)
- **Hold click** — charge weight (white tick = draw weight to the button)
- **Release** — deliver the stone
- **Hold click while it slides** — sweep: less friction, straighter line,
  farther carry, limited stamina per stone
- **◀ ▶ / A / D** — curl direction: LEFT bends the stone to the LEFT of the
  screen, RIGHT bends it to the RIGHT (verified headlessly, see Validation)
- **1 / 2 / 3** difficulty, **R** restart, **M** mute. Touch works too.

## What's inside (all numbers are in the code)
- **5 arenas** in a championship ladder — Crater Lake, Frozen Terraces,
  Fog Harbour (boss skip Captain Sinta), Merapi Slope (ash drift),
  Jayawijaya Peak (boss skip Ice Queen Nara) — each with its own ice
  friction, curl strength, drift and skip skill.
- **5 modes** — Championship, Quick Match (4 or 8 ends), Last Stone
  (**12 puzzles**, star ratings), Endless Ends (difficulty climbs, draft
  every end), Two Players hot-seat.
- **14 charms** drafted 1-of-3 between ends, every one a real effect:
  stronger sweeping, stamina, charge control, light/heavy stones, spin,
  longer preview, glass ice, FGZ guard style, hammer save, counting-stone
  glow, called-shot style, drift immunity, one rethrow.
- **Real curling structure** — alternating delivery, hammer to the loser of
  an end (blank keeps it), hog-line and back-line removal, free-guard zone,
  house scoring (only the closest team counts, one point per stone beating
  the opponent's best), extra ends on a tie, called shots
  (DRAW / GUARD / TAKEOUT / FREEZE) for style points.
- **Physics** — friction + speed drag, spin curl that grows as the stone
  slows, elastic stone-on-stone collisions with spin transfer, sweeping
  that genuinely changes the stone's fate.
- **AI skip** that draws, guards, freezes and takes out, with human-like
  aim/weight errors scaled by arena and difficulty (RELAXED / CLUB / CHAMPION).
- Generated WebAudio sound (slide, clack, sweep, score), particles, brush
  trail, end/hammer/score always on screen. Single static file, no assets,
  no network — open `game/index.html` offline in a desktop browser.

## Run it
```sh
node serve.ts        # then open http://localhost:8080
# or simply open game/index.html in Chrome
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```

## Validation (shown, not just claimed)
Method: headless Chromium loads `game/index.html` and runs physics/logic
checks through the game's own `window.__KAWAH` hooks — the same code that
plays. Reproduce with `node tests/audit.mjs --shots` (in the work folder).
- Content counts: 5 arenas / 14 charms / 12 puzzles / 5 modes / 3 difficulties.
- Curl orientation: LEFT throw stops at dx = −17.1 px (screen left),
  RIGHT throw at dx = +17.1 px (screen right).
- Draw weight stops at y = 169, button at y = 172.
- Weak throw (power 0.08) stops at y = 450, short of the hog line (348).
- Collision: struck stone moves 414 px; scoring fixture counts red = 2.
- AI-vs-AI full end terminates with a legal score; dossier.json is
  byte-identical across two runs of `node main.ts`.
- Screenshots are deterministic renders: `game/index.html?shot=play&seed=7`
  (also `menu`, `draft`, `end`) — cover shows the top-down sheet, house,
  stones of both teams, brush trail, and END / HAMMER / score on screen.
Alternatives tried and dropped: horizontal sheet (curl left/right became
ambiguous on screen — vertical sheet keeps LEFT = left), no-drag physics
(full-power stone flew 900+ px past the house; speed drag fixed it).
Limitation: free-guard zone is shown and scored for style, but guard
removal protection (full FGZ rule) is simplified; AI is parameter-based,
not a search engine.

## Brief checklist
Top-down sheet with house ✓ · stones from both teams ✓ · brush trail ✓ ·
end, hammer and score on screen ✓ · keyboard + mouse ✓ · static files,
offline, no network request ✓ · original idea/art/names/sounds ✓ ·
3–4 real screenshots in `screenshots/` ✓ · `main.ts` + vendored
`vendor/makefun-game.ts` ✓ · MIT license ✓

MIT — see LICENSE.
