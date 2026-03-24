**Filename:** 0138-title-glow-shimmer-rendering.md

# B-02 · Title glow halo and shimmer sweep rendering

**Area:** menu-ui
**Priority:** Critical

## Background

`src/systems/ui.nim` already tracks the state needed for title visual effects: `titleGlowHue` (updated every frame via `game.elapsedTime / 8.0`) and `titleShimmerX` / `titleShimmerTimer` (shimmer sweeps every 4.5s, tracking a 0–1 progress value across the title width). However, the comment at line 785 explicitly says "Title text — clean white on dark panel, no glow/shimmer" — neither effect is actually rendered. The title fade-in tween is also 0.4s but the spec calls for 0.6s.

## What to do

### 1. Extend title fade-in to 0.6s

In `triggerMenuEntrance()`, change the title tween duration from `0.4` to `0.6`:

```nim
discard startTween(menuTweenPool, 0.0, 1.0, 0.6, easeOutCubic,
  proc(v: float) = menuTitleAlpha = v)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0146-b-02-title-glow-halo-and-shimmer-sweep-rendering

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: State tracking for glow hue and shimmer position already exists; work is adding rendering code (glow halo with color cycling, shimmer sweep highlight) in ui.nim plus the trivial tween duration tweak — moderate Pixie/Boxy rendering complexity in a single file, likely one attempt.
