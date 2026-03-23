---
id: "0113"
title: "Add moving stack level (level 34, Bruno + Luca + Pip cross a chasm)"
filename: "0113-moving-stack-level.md"
status: ready
area: character-collision
**Depends:** 0112
---

**Area:** character-collision
**Depends:** 0112

## Goal

Add `level34` to `src/systems/levels.nim` — a three-character level where Bruno, Luca, and Pip must ride a moving platform across a wide chasm and then disassemble to reach exits at different heights.

## Background

The stacking mechanic is fully implemented (E-01, E-02). Level 33 introduces 2-character stacking. Level 34 extends this with a moving platform crossing, requiring coordinated traversal and ordered disassembly on the far side.

## Requirements

- `characters: @["pip", "luca", "bruno"]`
- A wide chasm (≥ 300px, too wide for any character to jump) splits the level.
- A moving platform ping-pongs across the chasm (horizontal travel, `pingPong: true`). Speed ~70–90.
- Far side has platforms at multiple heights so each character can reach their exit using their natural ability:
  - Bruno (heavy, slow jump): exits at ground level.
  - Luca (float, jump force −320): exits at a mid-height platform reachable with one jump from a near ledge.
  - Pip (doubleJump, jump force −380): exits at a high platform reachable with a double-jump from the mid platform or from Luca's head.
- Narration: `"They didn't always need the same things. But right now, they needed each other."`
- `starChallenge`: reasonable time target (~80s). Place the secret collectible somewhere on the high platform.
- `levelWidth: 1000.0`, `levelHeight: 500.0`
- Add `level34` to the `allLevels` constant and update the array size from `33` to `34`.

## Suggested layout

```nim
const level34* = Level(
  id: 34,
  name: "Carried",
  narration: "They didn't always need the same things. But right now, they needed each other.",
  characters: @["pip", "luca", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 200.0, height: 20.0),   # left ground
    Platform(x: 600.0, y: 460.0, width: 400.0, height: 20.0),   # right ground
    Platform(x: 640.0, y: 350.0, width: 160.0, height: 20.0),   # mid ledge (Luca exit)
    Platform(x: 680.0, y: 220.0, width: 130.0, height: 20.0),   # high ledge (Pip exit)
  ],
  hazards: @[
    Hazard(x: 200.0, y: 470.0, width: 400.0, height: 10.0),     # chasm spikes
  ],
  exits: @[
    Exit(x: 710.0, y: 170.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 660.0, y: 300.0, width: 40.0, height: 50.0, characterId: "luca"),
    Exit(x: 880.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[],
  doors: @[],
  movingPlatforms: @[
    MovingPlatform(waypoints: @[(x: 220.0, y: 460.0), (x: 560.0, y: 460.0)],
                   width: 110.0, height: 20.0, speed: 80.0,
                   pingPong: true, forward: true,
                   x: 220.0, y: 460.0, prevX: 220.0, prevY: 460.0),
  ],
  starChallenge: StarChallenge(timeTarget: 80.0, secretX: 700.0, secretY: 195.0),
  levelWidth: 1000.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0113-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition to levels.nim following an existing pattern with a complete suggested layout provided; no new logic or cross-module changes required, just defining a level constant and updating the allLevels array.
