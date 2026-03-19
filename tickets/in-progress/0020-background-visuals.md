# Implement atmospheric background rendering

**Area:** effects

Add atmospheric depth to the background in `src/systems/renderer.nim` or a new `src/systems/atmosphere.nim`:

1. Gradient background: dark navy (#1a1a2e) at top to slightly lighter (#2d2d44) at bottom
   - Render as 10-15 horizontal strips with interpolated colors
2. Floating background particles (15-20 particles):
   - Tiny dots (2x2 or 3x3 pixels) that drift slowly upward at 5-15 px/s
   - Very transparent (alpha 15-25)
   - Colors match the characters available in the current level (faded versions)
   - When a particle drifts off the top, respawn it at random x at the bottom
3. Subtle light shafts:
   - 2-3 vertical semi-transparent white rectangles (alpha 8-12, width 30-60px)
   - Slowly drift sideways at 2-5 px/s
   - Wrap around when they drift off screen
4. Render order: gradient bg -> light shafts -> floating particles -> platforms -> characters -> UI

Integrate: call atmosphere update in game.update() and render in renderGameplay() before platforms.

## Acceptance criteria
- Background has visible gradient instead of flat color
- Floating particles create subtle life
- Light shafts add depth
- Effects are very subtle — enhance mood without distracting
- `make test` passes

**Worktree:** /private/var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0020-background-visuals

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: New atmosphere module with three distinct subsystems (gradient, particles, light shafts) plus integration into game loop and render order across 2-3 files — straightforward SDL2 rendering logic but moderate volume of code, one attempt expected.
