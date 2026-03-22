---
id: "0088"
title: "Warm resonance flash when full group forms"
filename: "0088-full-group-resonance-flash.md"
area: limbic-resonance
---

**Area:** limbic-resonance

## Goal

Trigger a subtle warm amber screen flash the first time all active characters come within proximity range of each other in a level, marking the emotional peak of the group forming.

## Context

The glow blending block in `src/game.nim` (lines 854–864) already detects `fullGroup: bool` each frame. When `fullGroup` transitions from `false` to `true`, there is currently no distinct audiovisual event — the glow simply warms and expands over ~0.25s. A brief, low-opacity warm flash would give the player a felt moment: "we're all here."

`game.screenEffects.triggerFlash(color, duration)` exists in `src/systems/screenEffects.nim` and is already used for the death flash. The flash fades out over its duration.

`Game.screenEffects` is the receiver.

## What to do

### 1. Add `prevFullGroup` to the `Game` struct

In `src/game.nim`, in the `Game* = object` block, add:

```nim
prevFullGroup*: bool  # tracks fullGroup state for rising-edge detection

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0091-limbic-resonance

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change adding one bool field and ~5 lines of rising-edge detection calling an already-existing triggerFlash API, no integration risk.
