---
id: "0178"
title: "Felix-Ivy graceful landing combo"
priority: medium
status: open
area: combo-interactions
depends: ["0175"]
---

**Area:** combo-interactions
**Depends:** 0175

## Summary

When Felix and Ivy land within 0.15 s of each other, both receive a 0.5 s invulnerability window. A golden ring expands from their midpoint, both glows intensify, and a harmonic chime sounds.

## What to do

### Character fields (`src/entities/character.nim`)

Add two new fields to `Character`:

```nim
invulnTimer*:    float  # seconds remaining of invulnerability; 0 = vulnerable
lastLandingTime*: float # game.elapsedTime when this character last landed

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0178-combo-interactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Touches 4 files (character, physics, particles, audio) with well-specified but moderate logic — landing-time tracking, invulnerability guard, ring particle emission, and dual-tone procedural audio — all building on the existing combo framework from J-01.
