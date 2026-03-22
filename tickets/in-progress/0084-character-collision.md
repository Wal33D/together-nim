---
id: "0081"
title: "Add stacking tutorial level (Bruno + Pip)"
filename: "0081-stacking-tutorial-level.md"
area: character-collision
---

**Area:** character-collision

## Goal

Add a new stacking tutorial level as `level31` in `src/systems/levels.nim`. The level must be impossible to complete unless Pip stands on Bruno's head to reach the high exit ledge.

## Context

The stacking mechanic (E-01 / E-02) is fully implemented and tested. No existing level in the 30-level campaign requires stacking as a mandatory mechanic. This ticket adds the first such level.

Physics reference (from `src/constants.nim` and `src/entities/character.nim`):
- Gravity: 800.0 px/s²
- Pip: jumpForce -380, double-jump ability → max height ~90px per jump, ~180px double-jump total
- Bruno: jumpForce -280, heavy gravity (×1.3) → max height ~38px
- Bruno's height: 40px — standing on Bruno, Pip's feet start 40px higher

**Key constraint:** A platform surface at y=260 (200px above ground at y=460) is:
- Unreachable by Pip double-jumping from ground: Pip's feet peak at y=280, which is below y=260 in screen coordinates (cannot land)
- Reachable by Pip double-jumping from Bruno's head: feet start at y=420, peak at y=240, can land on y=260 ✓
- Unreachable by Bruno alone: max rise ~38px

## What to add

### `level31` definition

Add the following `const level31*` before the `allLevels` line at the bottom of `src/systems/levels.nim`:

```nim
const level31* = Level(
  id: 31,
  name: "Shoulders",
  narration: "Bruno held steady. He knew they needed him exactly where he was.",
  characters: @["pip", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 800.0, height: 20.0),  # ground
    Platform(x: 520.0, y: 260.0, width: 200.0, height: 20.0),  # high ledge — stacking target
  ],
  hazards: @[],
  exits: @[
    Exit(x: 600.0, y: 210.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 100.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[
    Button(x: 555.0, y: 250.0, width: 40.0, height: 10.0, doorId: 1, requiresHeavy: false),
  ],
  doors: @[
    Door(id: 1, x: 60.0, y: 380.0, width: 20.0, height: 80.0, isOpen: false),
  ],
  starChallenge: StarChallenge(timeTarget: 60.0, secretX: 660.0, secretY: 235.0),
  levelWidth: 800.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0084-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level constant to levels.nim following an existing pattern, with the exact definition provided in the ticket — minimal logic complexity and no integration risk.
