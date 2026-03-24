---
id: "0163"
title: "Level start camera overview pan"
filename: "0163-level-start-camera-overview.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

On first entry to a level, the camera briefly shows the full level layout then smoothly zooms and pans to the active character before handing control to the player.

**What to do:**

### 1. New camera state (`src/systems/camera.nim`)

Add to the camera type:
```nim
type
  OverviewPhase = enum
    opDone, opHold, opZooming

var
  overviewPhase: OverviewPhase
  overviewTimer: float
  overviewZoom: float        # current zoom (1.0 = normal)
  overviewTargetZoom: float  # zoom to fit level

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0173-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (camera.nim + game.nim) adding a camera state machine with zoom math, ease-in-out interpolation, bounding box calculation, and input skip — moderate logic but well-specified with existing camera infrastructure to build on.
