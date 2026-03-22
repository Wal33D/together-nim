---
id: "0081"
title: "Add moving platforms to Act 3 levels 13–15"
filename: "0081-moving-platforms-act3.md"
area: audio-gameplay
priority: medium
status: ready
---

**Area:** audio-gameplay

## Context

`MovingPlatform` infrastructure is complete — sinusoidal easing, rider displacement, collision resolution, and renderer waypoint-dot indicators all exist. Tests in `tests/test_physics.nim` cover basic platform motion and riding. However, levels 13–30 contain no moving platforms at all; only levels 5, 7, and 9 use the mechanic. Act 3 (levels 11–15) is where all six characters first appear together and the game complexity should ramp up.

## What to do

Add `movingPlatforms` entries to levels 13, 14, and 15 in `src/systems/levels.nim`. The inline data format is:

```nim
movingPlatforms: @[
  MovingPlatform(
    waypoints: @[(x: <startX>, y: <startY>), (x: <endX>, y: <endY>)],
    width: <w>, height: 20.0, speed: <px/s>,
    pingPong: true, forward: true,
    x: <startX>, y: <startY>, prevX: <startX>, prevY: <startY>
  ),
],

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0081-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file data entry in levels.nim adding MovingPlatform structs to 3 levels, following an existing pattern already used in levels 5/7/9 with all infrastructure complete.
