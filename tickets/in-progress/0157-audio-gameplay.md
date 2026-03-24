---
id: "0157"
title: "Moving platforms — verification and edge-case polish"
filename: "0157-moving-platforms-polish.md"
area: audio-gameplay
priority: medium
---

**Area:** audio-gameplay

**Context:** The `MovingPlatform` type, renderer, and basic physics integration exist. This ticket is verification and polish — confirm correctness and fix any remaining edge cases.

**What to verify / fix:**

1. **Sinusoidal interpolation** — platforms should ease in/out at waypoints. Confirm the waypoint lerp uses `smoothstep` or equivalent, not a linear `t`. If linear, replace with:
   ```nim
   let t2 = t * t * (3.0 - 2.0 * t)  # smoothstep

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0157-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Verification-focused ticket on an already-implemented feature — primarily reading 4 files to confirm correctness, with at most a small smoothstep fix in physics.nim if the lerp is linear.
