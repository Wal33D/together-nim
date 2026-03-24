---
id: "0175"
title: "Combo interaction system"
priority: high
status: open
area: combo-interactions
---

**Area:** combo-interactions

## Summary

Add a combo interaction framework to `src/systems/physics.nim` that detects valid character pairings, overrides normal jump physics with combo moves, enforces a cooldown, and emits a subtle sparkle when two characters are in a valid combo position.

## What to do

- After the normal jump check in `src/systems/physics.nim`, inspect whether the active character is stacked on (`ridingCharacterId != -1`) or adjacent to (<40 px gap) a specific partner character. Use **bumpy** AABB/distance checks and **vmath** for position math.
- Check against a hardcoded compile-time array of combo pairs: `(Pip, Bruno)`, `(Cara, Luca)`, `(Felix, Ivy)`. Define this table as a `const` array in `src/constants.nim` as `(ability1, ability2)` tuples mapping to combo procs.
- If a combo condition is met on jump input, override the normal jump with the combo move's physics response.
- Only one combo can be active at a time. Add `comboActive: bool` and `comboCooldown: float` to game state in `src/game.nim`. Decrement `comboCooldown` by `dt` each frame; a combo can only fire when `comboCooldown <= 0`.
- **Combo availability indicator:** When two characters are in valid combo position, call `emitComboReady(x, y, color1, color2)` (to be created in `src/systems/particles.nim`) to emit 2 particles per second between them:
  - Size: 2 px, alpha: 0.3, life: 0.4 s
  - Colors alternate between the two characters' colors
  - Midpoint of emission: midpoint between the two characters' positions

### New proc — `emitComboReady` in `src/systems/particles.nim`

```nim
proc emitComboReady*(x, y: float; color1, color2: chroma.Color) =
  ## Emit a single small sparkle particle at (x, y) alternating between color1 and color2.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0175-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Four-file additive change with well-specified combo detection logic in physics.nim, new particle proc following existing patterns, and simple state additions — moderate integration risk touching the central physics system but all changes are additive with clear specs.
