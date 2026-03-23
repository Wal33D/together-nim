---
id: "0131"
title: "Scene-specific mid-ground silhouette shapes"
filename: "0131-scene-specific-silhouettes.md"
status: ready
priority: low
area: visual-effects
---

# Scene-specific mid-ground silhouette shapes

**Area:** visual-effects

## Context

`renderMidGroundSilhouettes` in `src/systems/backdrop.nim` (line 299) draws identical rect columns for every backdrop scene. All five acts share the same silhouette vocabulary (plain rectangles of varying widths), so a dawnMeadow and an aetherPlane look structurally the same. Per-scene shape variation makes the mid-ground layer feel purposefully designed rather than generic.

## What to do

Modify `renderMidGroundSilhouettes` in `src/systems/backdrop.nim` to accept the current `BackdropScene` and vary shape geometry per scene:

- `dawnMeadow` — tapered tree silhouettes: for each column draw a wide base rect and a narrower top rect (2:1 width ratio) to suggest treetops.
- `riverValley` — rounded bush mounds: draw 2–3 stacked rects of decreasing width, centered horizontally, like a dome profile.
- `stoneRuins` — broken columns: draw the main pillar rect with a 30–50% narrower cap rect offset slightly left or right (alternating, seeded from index).
- `nightSky` — crystal spires: draw a tall narrow base with a short pointed tip (a 4-pixel-wide rect above the main column).
- `aetherPlane` — floating disconnected blocks: draw 2 separate rects vertically separated by a seeded gap of 10–20px.

All geometry uses `seededVal` for deterministic layout. Pass the `BackdropScene` from `renderBackdrop` (it is already available via `theme.scene`).

**Files:** `src/systems/backdrop.nim`

## Acceptance criteria

- Each backdrop scene renders visually distinct mid-ground silhouette profiles.
- Shapes scroll at the same 0.4x parallax rate as before.
- `seededVal` drives all shape parameters — same level always produces the same layout.
- `make test` passes (no compilation errors; no runtime changes to game logic).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0131-scene-specific-mid-ground-silhouette-shapes

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change to backdrop.nim with five distinct but structurally similar shape-drawing branches using existing seededVal infrastructure; moderate logic complexity from per-scene geometry math but no cross-module integration risk.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change to backdrop.nim adding five per-scene shape-drawing branches within an existing proc, using already-available seededVal and BackdropScene infrastructure; moderate geometry logic but no cross-module risk, one attempt expected.
