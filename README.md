# Omarkanoid

An Omarchy-themed 3D WebGL tribute to Taito's 1986 arcade classic **Arkanoid**, built as a single-file Three.js game for **Omarchy Game Vibes**. Pilot the **Vaus** spacecraft through all **32 classic stages** and shatter **DOH** in Round 33.

![Omarkanoid Gameplay](screenshot.png)

## Install on Omarchy

Install directly into **Game Vibes** from the terminal:

```bash
omarchy games vibes install https://github.com/layolayo/omarchy-omarkanoid-game
```

Or install from the Omarchy menu (**Install > Gaming > Game Vibes**), then open **Game Vibes** from the app launcher (`Super + Space`).

## Features

- **32 Classic Stages + Round 33 Boss (DOH):** All classic brick formations (including multi-hit silver bricks and indestructible gold corridors) culminating in the 16-hit Dimension Fortress showdown against DOH.
- **Authentic Arcade Feel & Proportions:** 11-column brick grid (`1.29 : 1` cabinet aspect ratio), capsule-matched Vaus physics with crisp edge shots up to ~70°, gradual rally speed ramp, and 3D hull detonation + warp-in respawn.
- **Classic Beveled Stage Decks & Deep-Space Backdrop:** Four cycling 3D-beveled decks (cobalt hex honeycomb, emerald circuit hubs, steel-cyan riveted bulkheads, crimson faceted diamonds) plus a dark DOH void, framed by procedural nebulae, dual-layer parallax stars, a ringed gas giant, and animated split blast-door enemy portals.
- **4 Stage-Specific Enemy Styles:** Each screen deploys its own signature obstacle cycling every 4 rounds:
  - **Opopo** *(Rounds 1, 5, 9…)* — red orb that hops off brick tops and bounces across the arena.
  - **Pyradok** *(Rounds 2, 6, 10…)* — green crystal that patrols shelves in crisp 90° stair-steps.
  - **Konerd** *(Rounds 3, 7, 11…)* — cyan ring tracing sweeping 360° looping spirals.
  - **Tri-Sphere** *(Rounds 4, 8, 12…)* — orange cluster ricocheting at sharp 45° diagonals.
- **Top 5 Arcade High Scores & Campaign Save:** Enter 3-letter initials when you crack the Top 5, with saved high scores and automatic campaign checkpoints between sessions.
- **Live Omarchy Theming:** Adapts automatically to your current dark or light Omarchy desktop theme, with synthesized Web Audio arcade sound effects and zero external dependencies beyond Game Vibes' bundled `three.min.js`.

## Screenshots

| Round 33 — DOH Boss | Light Theme (Live Omarchy Palette) |
| --- | --- |
| ![DOH Boss Battle](screenshot-doh.png) | ![Omarkanoid Light Theme](screenshot-light.png) |

## Controls

| Input | Action |
| --- | --- |
| `←` `→` / `A` `D` / `Mouse` | Steer the Vaus craft |
| `Space` / `Enter` / `Left Click` | Launch ball, release Catch, fire twin Lasers |
| `←` `→` *(on Title / Game Over)* | Pick starting round |
| `R` *(on Title)* | Start a fresh run from the selected round |
| `Esc` / `P` | Pause or resume (`Esc` on Title/End or `Q` when Paused returns to Game Vibes) |
| `M` | Toggle sound on/off |
| `?` | Open controls & capsule reference |

## Power-Up Capsules

| Pill | Name | Effect |
| --- | --- | --- |
| **L** | Laser | Deploys twin recoiling plasma cannons on the Vaus |
| **E** | Expand | Widens the Vaus craft |
| **C** | Catch | Magnetically catches the ball on contact until released |
| **S** | Slow | Reduces ball speed for tighter control |
| **D** | Disrupt | Splits the ball into up to 3 active balls |
| **B** | Break Warp | Opens the right-side warp gate to skip straight to the next round (+10,000 bonus) |
| **P** | +1 Vaus | Awards an extra Vaus craft |

## Scoring

- **Standard Bricks:** White `50`, Orange `60`, Cyan `70`, Green `80`, Red `90`, Blue `100`, Magenta `110`, Yellow `120`
- **Silver Bricks:** `50 × round number` (HP scales every 8 rounds)
- **Enemies:** `+100` (destroyed by ball, laser, or harmless Vaus contact)
- **Capsules:** `+1,000` (`+10,000` Break Warp bonus)
- **DOH (Round 33):** `+1,000` per hit (`16` hits total) + `+100,000` victory bonus (`+10,000` per remaining Vaus)
- **Extra Vaus:** Awarded at `20,000` points and every `60,000` points thereafter
