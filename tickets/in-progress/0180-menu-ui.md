---
id: "0180"
title: "Animated background characters drifting behind menu UI"
filename: "0180-menu-background-drifting-characters.md"
area: menu-ui
---

**Area:** menu-ui

## Context

The menu spec requires all 6 characters (unlocked = muted color, locked = silhouettes) to drift and bounce playfully across the screen **behind** all UI elements. This decorative layer lives in the Boxy rendering pass, not the Silky overlay.

## Task

Add a `MenuBgChar` struct (6 instances stored in `Game`) to track each background character's position, velocity, scale, and color alpha:

```nim
type
  MenuBgChar* = object
    pos*: Vec2
    vel*: Vec2
    scale*: float   # 0.5–1.0 for parallax depth
    colorAlpha*: float  # 0.6 for muted appearance
    charIndex*: int

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0180-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: New struct definition plus update/render logic across 2-3 files (game.nim, render_backend.nim), straightforward bounce physics and alpha-blended rendering with save-awareness for locked characters, one attempt expected.
