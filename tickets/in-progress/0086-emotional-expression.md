---
id: "0086"
title: "F-03 — Smooth pupil revert on proximity loss"
area: emotional-expression
priority: medium
status: ready
---

**Area:** emotional-expression

## Problem

When a character's `proximityTarget` transitions from a valid index to `-1` (the other character moves out of 80px range), the pupil offset snaps immediately from tracking the nearby character to the character's facing direction. The F-03 spec requires "smooth revert over 0.3s".

The lean (`proximityLean`) already lerps smoothly. Color brightening already fades naturally as the distance-based factor reaches 0 near the 80px boundary. Only the pupil offset snaps.

## What to do

Add a `pupilOffset: float` field to `Character` in `src/entities/character.nim` (range −1.0 to +1.0). Initialize it to `0.0` in `newCharacter`.

In `src/systems/renderer.nim`, replace the existing binary `pupilOffset: cint` local (computed from `proximityTarget` or `lookDir` or `facingRight`) with a lerp toward the character's `ch.pupilOffset` field:

```nim
let pupilOffset: cint = if ch.pupilOffset >= 0.33: 1 elif ch.pupilOffset <= -0.33: -1 else: 0

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0086-emotional-expression
