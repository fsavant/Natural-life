# Natural Life 🌿

A single-file, vanilla-JS platformer starring **Nano**. No build step, no dependencies — just open the HTML file in a browser and play.

Canvas is **1400×600** and scales with CSS to fit any window. Desktop / keyboard only.

---

## Files in this package

| File | Purpose |
|------|---------|
| `natural-life.html` | The full game (self-contained: HTML + CSS + JS + base64-embedded music). |
| `index.html` | Identical copy of the game — used for **GitHub Pages** deployment. |
| `README.md` | This file. |

`natural-life.html` and `index.html` are byte-for-byte identical. Keep both so GitHub Pages serves `index.html` automatically while you keep the descriptive name locally.

---

## How to run

**Locally:** double-click `natural-life.html` (or `index.html`). That's it.

**GitHub Pages:**
1. Push `index.html` to the repo root (branch `main` or `gh-pages`).
2. Repo → Settings → Pages → Source: your branch, root folder.
3. Open the published URL.

**Android (Capacitor):** point the Capacitor `webDir` at the folder containing `index.html`, then `npx cap sync` and build.

---

## Controls (keyboard)

| Action | Keys |
|--------|------|
| Move | Arrows / A D |
| Jump | ↑ / W / Space |
| Throw bean | X / J / F / K / Right Alt |
| Run (1.5×) | Left Shift (hold) |
| Auto-throw toggle | Right Ctrl |
| Menu confirm | Enter / Space |
| Settings | ⚙ button, top-right of the canvas |

---

## Gameplay

- **20 levels** across three themes — city (1–9), underground/cave (10–14), night/neon (15–20).
- **Level 21 = boss fight** against the "boyfriend" captor's guardian:
  - **Phase 1 (Glam Queen):** 6 HP, periodically runs back to heal — burst her down between heals.
  - **Phase 2 (Ugly Crone):** chases you, radial heart bursts, arcing apples, and a rolling charge (can't be stomped mid-roll).
- Beat the boss → **victory cutscene** → Nano frees her boyfriend.
- **Grow-bean power-up** respawns on a random platform every 30 s.

## Ranking / high scores

- After **winning** or a **game over**, a name-entry panel pops up (Enter or the button confirms; default name is "Nano").
- Scores are saved to `localStorage` (`naturalLifeRanking`), top 10, sorted by score.
- The player's **name is shown** on the win screen's top-3 list and in the 🏆 **Ranking** overlay (reachable from the main menu), alongside score, coins, level, and date.

## Music

Real MP3s are base64-embedded in the file. Toggle with **🎵 Music: On/Off** in Settings (⚙).

| Where | Track |
|-------|-------|
| Levels 1–9 | City |
| Levels 10–14 | Underground |
| Levels 15–20 | Neon light |
| Boss (21) | Boss fight |
| Menu / win / game over | Main menu |

---

## Recent fixes (this version)

- Fixed a corrupted CSS media query that was permanently hiding the ⚙ settings button; restored it with a proper mobile `@media` rule.
- Fixed a startup crash (`Cannot read properties of null (reading 'addEventListener')`) caused by leftover gamepad button bindings after the on-screen gamepad was removed. `bindBtn` now safely no-ops on missing elements.
- **Ranking names:** the win screen's top-3 now shows each finisher's **name** (previously only score/coins/level). The fallback win path also routes through the name-entry panel so a finisher's name is always recorded.

---

## Conventions

- Single self-contained file — no external assets, no build.
- All audio is base64-embedded inside `<audio>` tags before `</body>`.
- Every `localStorage` access is wrapped in try/catch (safe in sandboxed environments).
- After any JS edit: extract the `<script>` block and run `node --check` before shipping.

## Tuning knobs (quick reference)

```
GRAV=0.7  MAXFALL=16  MOVE=0.55  MAXSPD=3.4  FRIC=0.78  JUMP=-13.4
SMALL_W/H=28/34   BIG_W/H=34/54   GROUNDY=H-72
TOTAL_LEVELS=20   (boss = level 21)

Boss P1: hp=6  vx=-1.4  healTimer=300
Boss P2: hp=5  rollSpd=9.5  radialCD=175  appleCD=100
Grow-bean respawn: every 1800 frames (~30 s)
```

## Possible next steps

- Hand-designed level layouts instead of procedural.
- Cockroaches that actively chase/dive at Nano.
- Damaging pipe drips in the underground theme.
- Multiple save slots.
- Remote leaderboard for high scores.
