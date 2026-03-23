---
id: "0132"
title: "Foreground parallax detail strip"
filename: "0132-foreground-parallax-strip.md"
status: ready
priority: low
area: visual-effects
---

# Foreground parallax detail strip

**Area:** visual-effects

## Context

`src/systems/backdrop.nim` currently has three depth layers: horizon bands (~0.05–0.12x), mid-ground silhouettes (0.4x), and near-ground detail (0.8x). A foreground strip scrolling faster than the camera (1.2x) would complete the depth illusion by showing elements that race past the player. This is the last missing parallax tier.

## What to do

Add a `renderForegroundStrip` proc in `src/systems/backdrop.nim`:

- Scroll at **1.2x** camera speed — moves faster than the camera offset.
- Renders a 20–28px tall band anchored at `DEFAULT_HEIGHT - 20` (very bottom of viewport).
- Draws dense overlapping rects (width 8–28px, height 4–16px) using `seededVal(act, i * 7 + 200, ...)` for deterministic positions.
- Color: the act palette color (passed in as `chroma.Color`) lightened by 0.15 using `chroma.lighten`, at alpha 160.
- Wrap with the same double-draw technique as `renderNearGroundDetail` to avoid gaps at screen edges.

Call `renderForegroundStrip(renderer, actColor, act, camX)` at the end of `renderBackdrop`, after `renderNearGroundDetail` and before `renderWaterShimmer`.

Use `chroma` (already imported) for the lighten call. Use `seededVal` (already in file) for deterministic layout.

**Files:** `src/systems/backdrop.nim`

## Acceptance criteria

- A thin band of fast-scrolling foreground rects is visible at the screen bottom.
- Strip scrolls noticeably faster than the near-ground layer.
- Color shifts with act transitions (warm amber → soft cyan → etc.).
- No visual tearing — rects wrap correctly at screen edges.
- `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0132-foreground-parallax-detail-strip

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 11
- reasoning: Single-file addition of one new proc in backdrop.nim following the exact same pattern as existing renderNearGroundDetail, with clear parameters and no integration risk.
