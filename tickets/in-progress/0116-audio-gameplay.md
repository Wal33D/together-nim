---
id: "0116"
title: "Remove dead FRICTION and AIR_RESISTANCE constants"
filename: "0116-remove-dead-friction-constants.md"
status: ready
priority: low
area: audio-gameplay
---

**Area:** audio-gameplay

## Context

`src/constants.nim` still exports `FRICTION = 0.85` and `AIR_RESISTANCE = 0.95` from the old friction-based horizontal movement model. The D-03 acceleration rewrite replaced these with `GroundAccelTime`, `GroundDecelTime`, and `AirControlFactor`. A grep across `src/` confirms `FRICTION` and `AIR_RESISTANCE` are defined but never referenced.

## What to do

- In `src/constants.nim`, delete the two lines:
  ```nim
  const FRICTION* = 0.85
  const AIR_RESISTANCE* = 0.95

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0116-audio-gameplay

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 3
- reasoning: Deleting two unused constant lines from a single file with no downstream references — a straightforward removal with zero integration risk.

## Prediction
- predicted_difficulty: trivial
- predicted_duration_minutes: 3
- reasoning: Deleting two unused constant lines from a single file with no downstream references — a straightforward removal with zero integration risk.
