---
id: "0112"
title: "Add stacking tutorial level (level 33, Bruno + Pip)"
filename: "0112-stacking-tutorial-level.md"
status: ready
area: character-collision
---

**Area:** character-collision

## Goal

Add `level33` to `src/systems/levels.nim` — a simple two-character level that teaches the stacking mechanic. Bruno serves as a platform for Pip to reach a ledge that is unreachable solo.

## Background

E-01 (character–character AABB collision) and E-02 (stacking/riding) are fully implemented and tested. Level 32 ("Towers") already demonstrates a triple-stack (Bruno + Luca + Pip). Level 33 should serve as the introductory stacking lesson using only two characters: Bruno and Pip.

## Requirements

- `characters: @["bruno", "pip"]`
- Ground platform spans the full width at y=460.
- One high ledge at **y=255** (surface), width ≥ 150px, placed in the right half of the level.
  - Pip's double-jump from ground reaches a maximum of ~280px above ground (feet), which is ~180px of vertical clearance. The ledge at 205px clearance (460−255) is just beyond solo reach.
  - From atop Bruno (40px tall), Pip's feet start 40px higher (y=420), giving ~220px clearance — enough to reach the ledge. ✓
- Bruno's exit at ground level (right side, under the ledge).
- Pip's exit on the high ledge.
- Narration: `"Bruno held steady. He knew they needed him exactly where he was."`
- `starChallenge`: `timeTarget: 60.0`. Place `secretX`/`secretY` at a reachable but non-obvious spot on or near the high ledge.
- `levelWidth: 800.0`, `levelHeight: 500.0`
- Add `level33` to the `allLevels` constant and update the array size from `32` to `33`.

## Suggested layout

```nim
const level33* = Level(
  id: 33,
  name: "Shoulders",
  narration: "Bruno held steady. He knew they needed him exactly where he was.",
  characters: @["bruno", "pip"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 800.0, height: 20.0),   # ground
    Platform(x: 480.0, y: 255.0, width: 200.0, height: 20.0),   # high ledge
  ],
  hazards: @[],
  exits: @[
    Exit(x: 590.0, y: 205.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 650.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[],
  doors: @[],
  movingPlatforms: @[],
  starChallenge: StarChallenge(timeTarget: 60.0, secretX: 510.0, secretY: 230.0),
  levelWidth: 800.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0112-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level constant to levels.nim following an existing well-established pattern, with a suggested layout provided verbatim — only requires appending the definition and updating the allLevels array size and contents.
