---
id: "0164"
title: "Per-act environmental background atmosphere details"
filename: "0164-per-act-environmental-backgrounds.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

**Depends:** 0156

Add act-specific atmospheric detail layers to the backdrop: clouds in Act 1, rain in Act 2, wind streaks in Act 3, falling leaves in Act 4, rising light particles in Act 5.

**What to do:**

### 1. Environmental element type (`src/systems/backdrop.nim`)

```nim
const MaxEnvElements = 12

type
  EnvElement = object
    x, y: float
    vx, vy: float
    alpha: float
    width, height: float
    phase: float   # for sinusoidal variation

var
  envElements: array[MaxEnvElements, EnvElement]
  envFadeAlpha: float      # 0..1, used during act crossfade
  prevActEnvFade: float    # fade-out of old act's elements

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0174-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Primarily single-file change to backdrop.nim with moderate logic (5 act-specific element behaviors, recycling, crossfade), well-specified patterns, one attempt expected.
