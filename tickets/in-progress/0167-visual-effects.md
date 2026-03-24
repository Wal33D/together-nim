---
id: "0157"
title: "Landing and death shake presets + multi-shake support"
filename: "0157-shake-presets-and-multi-shake.md"
area: visual-effects
priority: high
status: ready
---

**Area:** visual-effects

Expand the camera shake system with additional presets and additive multi-shake support.

**Context:** `src/systems/camera.nim` has a working single-shake system (C-08a, complete). This ticket adds: (1) multi-shake blending, (2) landing shake, (3) hazard contact shake + red flash, (4) button activation rumble, and (5) tunes the existing death shake.

**What to do:**

### 1. Multi-shake upgrade (`src/systems/camera.nim`)

Replace the single `shakeTimer` / `shakeIntensity` fields with a fixed-size array of up to 4 active shakes:

```nim
type
  Shake = object
    timer: float
    duration: float
    intensity: float

const MaxShakes = 4

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0167-visual-effects

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Architectural refactor of single-shake to multi-shake array across 4 files, plus wiring 3 new trigger points (landing, hazard, button) through game/physics integration boundaries — likely needs 2 attempts due to cross-module coordination and red flash overlay addition.

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Architectural refactor of single-shake to multi-shake array across 4 files, plus wiring 3 new trigger points (landing, hazard, button) through game/physics integration boundaries — likely needs 2 attempts due to cross-module coordination and red flash overlay addition.
