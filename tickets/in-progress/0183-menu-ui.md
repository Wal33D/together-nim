---
id: "0183"
title: "Level progress indicator near Continue button"
filename: "0183-continue-level-progress-indicator.md"
area: menu-ui
---

**Area:** menu-ui

## Context

Below or beside the "Continue" button, the spec requires a compact row of act-colored blocks showing level completion: filled = complete, outlined = available/incomplete, dim = locked. This gives players a quick visual sense of their progress before committing to Continue.

## Task

In `src/systems/ui.nim`, inside `renderMenu()`, after rendering the "Continue" button:

1. If no save progress exists (`!hasSaveProgress()`): render nothing (Continue is already dimmed).
2. If save exists: render a compact progress strip below the Continue button (4–6 px below button bottom edge):
   - 30 small squares (6 per act, 5 acts), each 8×8 px, 2 px gap between squares, 6 px gap between act groups.
   - Center the strip horizontally under the button.
   - Color each square with the act's color. Use `chroma` `darken()` for the locked variant.
   - **Filled** (act color, full alpha): `levelCompleted(levelIndex, save)` returns true.
   - **Outlined** (act color border, transparent fill): level is available but not completed.
   - **Dim** (act color at 25% alpha, no border): level locked.
3. Strip fades in over 0.2 s after buttons appear (use `menuTweenPool` — already in ui.nim).
4. Keep within the button zone (y=160–320) — the strip is directly attached to the Continue button, not a separate zone.

## Acceptance

- Fresh save: no progress strip visible.
- After completing some levels: correct blocks filled/outlined/dim.
- Strip fades in shortly after menu enters.
- Strip is horizontally centered under Continue button and not clipped.

**Files:** `src/systems/ui.nim`, `src/systems/save.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0183-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file rendering addition in ui.nim's renderMenu() using existing tween pool and save system infrastructure; straightforward loop over 30 level squares with positioning math and three visual states, one attempt expected.
