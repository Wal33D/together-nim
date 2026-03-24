---
id: "0139"
title: "Isolation desaturation — lonely characters lose color"
filename: "0139-isolation-desaturation.md"
area: limbic-resonance
priority: medium
---

# 0139 · Isolation desaturation — lonely characters lose color

**Area:** limbic-resonance
**Priority:** medium

## Context

`isolationTimer` accumulates (in `src/game.nim`) whenever a character has no neighbour within `ProximityFar` (200px), and resets to 0 on contact. It is currently used only to modulate glow pulse amplitude in the renderer (`lonelinessAmp`). The "separation = loneliness" emotional goal calls for a stronger visual signal: a lonely character should visibly lose color — looking washed-out and grey — and bloom back to full color when they reconnect.

## What to do

**In `src/entities/character.nim`:**

Add a field `isolationSat*: float` (default `0.0` — fully saturated):
```nim
isolationSat*: float  # 0.0 = full colour, 1.0 = near-greyscale (loneliness)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0145-0139-isolation-desaturation-lonely-characters-lose-color

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file change (character entity, game loop, renderer) adding a new desaturation field driven by existing isolationTimer, with color manipulation via already-imported Chroma — moderate logic but well-defined integration points, one attempt expected.
