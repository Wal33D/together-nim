---
id: "0181"
title: "Menu ambient particle field"
filename: "0181-menu-ambient-particles.md"
area: menu-ui
---

**Area:** menu-ui

## Context

The menu spec requires ~15 slow-drifting ambient particles across the full screen: warm colors (soft gold, pale pink, light teal), low alpha (0.2–0.4), upward drift (10–20 px/s), and a gentle sine wave on the X axis. These create warmth without distraction.

## Task

In `src/systems/particles.nim`, add an `emitMenuAmbient(particles: var seq[Particle], screenW, screenH: float)` proc:

1. If fewer than 15 menu-ambient particles are alive, emit one new particle:
   - Spawn at random X across full screen width, Y at bottom + small random offset.
   - Velocity: `vy = -(10 + rand(10))` (upward), `vx = 0` (sine-driven separately).
   - Color: randomly choose soft gold `rgba(255, 215, 100, ...)`, pale pink `rgba(255, 180, 180, ...)`, or light teal `rgba(150, 230, 220, ...)` at alpha 0.2–0.4.
   - Life: 4–6 s.
   - Tag particles as `ambient` type so they are not cleared by level transitions.
2. In the ambient particle update, add a sine-wave X oscillation: `x += sin(lifetime_elapsed * 1.5 + phase) * 15 * dt`.
3. Emit these from the menu update loop in `src/game.nim` (or `src/systems/ui.nim` `renderMenu()` — whichever already owns the `menuAtmosphere` update).
4. Render them as small soft circles (radius 2–3) using the Boxy layer in `renderMenu()`, behind UI but above the bouncing characters background.

## Acceptance

- Menu shows ~15 slowly rising colored particles.
- They gently oscillate on X as they rise.
- Alpha is very low — warmth hint only, not distracting.
- Particles respawn continuously; no sudden disappearance.

**Files:** `src/systems/particles.nim`, `src/game.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0181-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Straightforward particle emission proc with well-specified parameters, building on existing particle infrastructure and menuAtmosphere hook in game.nim; two files touched with simple math (sine wave, random color selection), one attempt expected.
