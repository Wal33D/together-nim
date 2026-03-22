---
id: "0082"
title: "Add triple-stack level (Bruno + Luca + Pip)"
filename: "0082-triple-stack-level.md"
area: character-collision
---

**Area:** character-collision

**Depends:** 0081

## Goal

Add a triple-stack level as `level32` in `src/systems/levels.nim`. The level requires Bruno (base) + Luca (middle) + Pip (top) stacked to reach the highest exit. Exits are at three different heights, forcing the team to disassemble in a specific order.

## Context

Stacking mechanics are fully implemented. Ticket 0081 adds the two-character stacking tutorial as `level31`. This ticket extends the mechanic to a three-character stack.

Physics reference:
- Bruno height: 40px, jump height ~38px
- Luca height: 28px, jump height ~160px (float gravity = 320 px/s², jumpForce -320)
- Pip height: 24px, jump height ~180px double-jump total

**Stack geometry from ground (y=460):**
- Bruno's top: y=460−40=420
- Luca on Bruno, Luca's top: y=420−28=392
- Pip on Luca, Pip's feet: y=392 → double-jump peak: y=392−180=212

**Reachability of a platform at y=220:**
- Pip alone from ground: feet peak at y=280 → CANNOT reach y=220 ✗
- Pip on Bruno only: feet start at y=420, peak at y=240 → CANNOT reach y=220 ✗
- Pip on Luca only: Luca height 28px, feet start at y=432, peak at y=252 → CANNOT reach y=220 ✗
- Pip on Bruno+Luca (triple stack): feet at y=392, peak at y=212 → CAN reach y=220 ✓

**Luca's independent reach:** With float gravity, Luca jumps ~160px → from ground, feet reach y=300. Luca can independently reach a platform at y=330 (130px rise, within his 160px capability).

## What to add

### `level32` definition

Add after `level31` and before the `allLevels` line:

```nim
const level32* = Level(
  id: 32,
  name: "Towers",
  narration: "Pip had never been this high. She could see everything from up here.",
  characters: @["pip", "luca", "bruno"],
  platforms: @[
    Platform(x: 0.0,   y: 460.0, width: 900.0, height: 20.0),  # ground
    Platform(x: 580.0, y: 330.0, width: 150.0, height: 20.0),  # mid ledge — Luca's exit
    Platform(x: 600.0, y: 220.0, width: 120.0, height: 20.0),  # top ledge — Pip's exit (triple stack only)
  ],
  hazards: @[],
  exits: @[
    Exit(x: 620.0, y: 170.0, width: 40.0, height: 50.0, characterId: "pip"),
    Exit(x: 640.0, y: 280.0, width: 40.0, height: 50.0, characterId: "luca"),
    Exit(x: 100.0, y: 410.0, width: 40.0, height: 50.0, characterId: "bruno"),
  ],
  buttons: @[
    Button(x: 610.0, y: 210.0, width: 40.0, height: 10.0, doorId: 1, requiresHeavy: false),
  ],
  doors: @[
    Door(id: 1, x: 60.0, y: 380.0, width: 20.0, height: 80.0, isOpen: false),
  ],
  starChallenge: StarChallenge(timeTarget: 75.0, secretX: 670.0, secretY: 195.0),
  levelWidth: 900.0,
  levelHeight: 500.0,
)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0085-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file addition of a level definition constant in levels.nim following an established pattern from ticket 0081, with no logic changes or cross-module integration required.
