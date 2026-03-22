---
id: "0088"
title: "F-EX — Proximity-triggered sparkle particles on first contact"
area: emotional-expression
priority: low
status: ready
---

**Area:** emotional-expression

## Goal

When two characters first enter each other's proximity range (the `proximityTarget` field transitions from `-1` to a valid index), emit a small burst of sparkle particles from the midpoint between them. This reinforces the emotional connection moment visually. The existing particle system (`src/systems/particles.nim`, 289 lines, 14 emission types) already supports this.

## What to do

**1. Add a `prevProximityTarget: int` field to `Character`** in `src/entities/character.nim`, initialized to `-1` in `newCharacter`.

**2. In `src/game.nim`**, inside the proximity update loop (after `proximityTarget` is set), detect first contact and emit particles:

```nim
const SparkleCount = 5

# Detect new proximity contact
if game.characters[i].proximityTarget >= 0 and
   game.characters[i].prevProximityTarget < 0:
  # Midpoint between the two characters
  let other = game.characters[game.characters[i].proximityTarget]
  let midX = (characterCenterX(game.characters[i]) + characterCenterX(other)) / 2.0
  let midY = (characterCenterY(game.characters[i]) + characterCenterY(other)) / 2.0
  let sparkColor: Color = (r: 255'u8, g: 240'u8, b: 180'u8)
  for _ in 0 ..< SparkleCount:
    emitSparkle(game.particles, midX, midY, sparkColor)

game.characters[i].prevProximityTarget = game.characters[i].proximityTarget

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0088-detect-new-proximity-contact

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Two-file change with minimal logic — adds one field to Character and a small conditional block in the proximity loop using an already-existing emitSparkle function, with the exact code provided in the ticket.
