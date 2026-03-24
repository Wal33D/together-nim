---
id: "0179"
title: "Remove menu title colored glow and add dark drop shadow"
filename: "0179-title-remove-glow-add-shadow.md"
area: menu-ui
---

**Area:** menu-ui

## Context

`renderMenu()` in `src/systems/ui.nim` currently draws a color-cycling glow halo and shimmer sweep behind the "TOGETHER" title. The spec requires clean white text with **no colored glow** — only a subtle dark drop shadow for depth.

## Task

1. In `src/systems/ui.nim`, locate the title glow/shimmer code inside `renderMenu()` (the color-cycling halo and shimmer sweep). Delete it entirely.
2. Replace with a single dark drop shadow: draw the title string once in `rgba(0, 0, 0, 0.25)` at offset `(2, 3)` before drawing the white title on top.
3. The white title text must remain alpha-animated (0.6 s ease-out-cubic fade on menu enter) — keep that tween; only remove the glow/shimmer.
4. Confirm no other proc re-adds a colored halo to the title.

## Acceptance

- Menu opens: title fades in as crisp white.
- No colored glow, no shimmer sweep, no color cycling behind the title.
- Subtle dark shadow visible at 2–3 px offset.

**Files:** `src/systems/ui.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0179-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in ui.nim: delete existing glow/shimmer code block and add two lines for a dark drop shadow draw call, with a quick grep to confirm no other proc re-adds the halo.
