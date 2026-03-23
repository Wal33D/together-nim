---
id: "0112"
title: "Add stacking tutorial level (Bruno + Pip ledge)"
filename: "0112-stacking-tutorial-level.md"
**Area:** character-collision
**Priority:** medium
---

## Goal

Add a new level (level 33) to `src/systems/levels.nim` that teaches the stacking mechanic. Pip must stand on Bruno's back to reach a high ledge she cannot reach from the ground alone.

## Design

**Characters:** `["bruno", "pip"]`

**Puzzle:** A single tall ledge sits at a height Pip can reach by double-jumping from Bruno's top (Bruno is 40px tall; from his head, Pip's double-jump should clear another ~90-100px), but cannot reach by double-jumping from the ground (the ledge top is ~140-150px above the floor). Bruno's exit is at ground level. Pip's exit is on the high ledge.

**Layout sketch:**
- Ground platform spanning most of the level width (e.g., `y: 460`)
- A wall or gap forces Bruno to stop at a specific base position
- High ledge at roughly `y: 310` (150px above ground) — reachable from Bruno's head but not the ground
- Bruno's exit at ground level on the right (after Pip reaches hers)
- Pip's exit at the top of the high ledge

**Narration:** `"Bruno held steady. He knew they needed him exactly where he was."`

**Star challenge:** `timeTarget: 60.0` (reasonable for learning the mechanic)

## Implementation

1. Add `const level33*` to `src/systems/levels.nim` using the existing `Level(...)` pattern.
2. Change `const allLevels*: array[32, Level]` to `array[33, Level]` and append `level33`.
3. Ensure `starChallenge` and `secretX/secretY` are set to reasonable values.

Follow the `Level(...)` constant syntax used for existing levels. Do not add a `movingPlatforms` field unless needed (check existing levels for optional-field patterns).

## Verification

- `make test` must pass (no compilation errors).
- Play the level: Pip cannot reach the high ledge with a ground double-jump alone; landing on Bruno's head and then double-jumping reaches it.
- Bruno's exit triggers when Bruno reaches his zone; Pip's exit triggers independently.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0114-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file data addition to levels.nim following an established Level(...) pattern with no logic changes; stacking mechanics already implemented, so this is purely defining platform/exit coordinates and narration.
