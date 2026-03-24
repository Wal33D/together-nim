---
id: "0156"
title: "Control curve tuning — acceleration ramp for horizontal movement"
filename: "0156-control-curve-tuning.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** Horizontal movement currently snaps instantly to max speed. Adding acceleration and deceleration ramps will make movement feel more natural and responsive.

**What to do:**

1. Add the following constants to `src/constants.nim`:
   ```nim
   const
     GroundAccelTime = 0.08   # seconds to reach max speed from rest
     GroundDecelTime = 0.05   # seconds to decelerate to zero
     AirControlFactor = 0.6   # multiplier on ground accel while airborne

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0156-audio-gameplay

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Two-file change adding constants and replacing instant velocity with acceleration/deceleration ramps in physics — well-specified math logic with moderate integration into existing per-character movement, one attempt expected.
