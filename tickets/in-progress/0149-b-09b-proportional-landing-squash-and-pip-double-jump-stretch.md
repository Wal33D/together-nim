**Filename:** 0141-proportional-landing-pip-double-jump.md

# B-09b · Proportional landing squash and Pip double-jump stretch

**Area:** menu-ui
**Priority:** Critical

## Background

`triggerLanding()` in `src/entities/character.nim` (line 212) always sets `squashX = 1.3`, `squashY = 0.7` regardless of how far the character fell. `triggerJump()` (line 217) always sets `squashX = 0.7`, `squashY = 1.3` for every jump — including Pip's double jump, which should produce a smaller secondary stretch.

The call site for landing is `src/systems/physics.nim` line 229: `c.triggerLanding()`. The call site for jumping (including double jump) is `src/game.nim` line 115: `c.triggerJump()`.

`MAX_FALL_SPEED = 600.0` is the terminal velocity constant in `src/constants.nim`.

## What to do

### 1. Make `triggerLanding` accept fall velocity

Change the signature and implementation in `src/entities/character.nim`:

```nim
proc triggerLanding*(c: var Character, vy: float = 300.0) =
  ## Apply landing squash proportional to fall velocity.
  const
    MinLandingVy = 80.0   # below this threshold, skip the squash
    MaxLandingVy = 600.0  # MAX_FALL_SPEED — maps to full intensity
  let intensity = clamp((vy - MinLandingVy) / (MaxLandingVy - MinLandingVy), 0.0, 1.0)
  if intensity < 0.1:
    return
  c.squashX = 1.0 + 0.3 * intensity
  c.squashY = 1.0 - 0.3 * intensity
  c.landingTimer = 0.15

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0149-b-09b-proportional-landing-squash-and-pip-double-jump-stretch

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Three files touched but changes are small and precisely specified with exact code snippets, line numbers, and formulas — essentially a guided copy-paste with minimal integration risk.
