---
id: "0100"
filename: "0100-menu-ambient-particles.md"
title: "Verify and enhance menu ambient particles"
area: menu-ui
---

**Area:** menu-ui

## Goal

Ensure the main menu has a gentle ambient particle field: ~15 slow-drifting dots in warm colors (soft gold, pale pink, light teal), 4–6s lifetime, gentle upward drift, slight sine wave on X, alpha 0.2–0.4. Creates warmth without distraction.

## What exists

`menuAtmosphere` field on `Game` in `src/game.nim` and `src/systems/atmosphere.nim`. Particles already exist but may not match the spec parameters.

## What to check and change

1. Read `src/systems/atmosphere.nim` and `src/game.nim` to find where `menuAtmosphere` is initialised and updated.

2. Verify (or set) these parameters for `menuAtmosphere`:
   - Max particles: 15
   - Lifetime: 4.0–6.0s (randomised per particle)
   - Upward Y velocity: -10 to -20 px/s
   - Sine drift on X: amplitude ~8px, frequency ~0.5 Hz
   - Alpha range: 0.2–0.4
   - Colors: three warm palette entries — soft gold `ColorRGBA(255, 220, 140, 80)`, pale pink `ColorRGBA(255, 190, 200, 70)`, light teal `ColorRGBA(160, 230, 220, 70)`

3. If `menuAtmosphere` is already close but off on a few params, update the initialisation constants. If it uses a different particle shape, keep it (dots are fine).

4. Ensure `menuAtmosphere` is updated every frame when `state == menu` and rendered below the Silky overlay.

## Files

`src/systems/atmosphere.nim`, `src/game.nim`, `src/systems/renderer.nim`

## Testing

- Enter menu: ~15 small dots drift slowly upward with slight side-to-side wobble.
- Colors are warm (gold / pink / teal tones).
- Particles are subtle — do not draw attention away from title or buttons.
- Particles respawn continuously (not a one-shot burst).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0100-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Particle system already exists; task is verifying and tweaking initialization constants (count, lifetime, velocity, colors, alpha) across 1-2 files with no new logic or integration risk.
