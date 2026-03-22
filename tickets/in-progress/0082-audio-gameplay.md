---
id: "0082"
title: "Add moving platforms to select Act 4–5 levels"
filename: "0082-moving-platforms-acts4-5.md"
area: audio-gameplay
priority: medium
status: ready
---

**Area:** audio-gameplay

## Context

Acts 4 and 5 (levels 16–30) contain no moving platforms. This ticket adds them to four strategically chosen levels across the final two acts, reinforcing theme escalation. The infrastructure is complete — see ticket 0081 for the data format.

```nim
movingPlatforms: @[
  MovingPlatform(
    waypoints: @[(x: <startX>, y: <startY>), (x: <endX>, y: <endY>)],
    width: <w>, height: 20.0, speed: <px/s>,
    pingPong: true, forward: true,
    x: <startX>, y: <startY>, prevX: <startX>, prevY: <startY>
  ),
],

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0082-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Pure data-entry task adding MovingPlatform structs to 4 existing level definitions in levels.nim; infrastructure fully exists from ticket 0081, so this is single-file with no logic changes and one attempt expected.
