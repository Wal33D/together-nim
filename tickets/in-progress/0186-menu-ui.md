---
id: "0186"
title: "Button press warmth flash overlay"
filename: "0186-menu-button-warmth-flash.md"
area: menu-ui
---

**Area:** menu-ui

## Context

The `warmthFlashAlpha` variable already exists in `src/systems/ui.nim` but no render call uses it. On menu button activation, a very subtle full-screen gold overlay should briefly flash (0.1 s) before the state transition.

## Task

In `src/systems/ui.nim`:

1. Confirm `warmthFlashAlpha: float` exists (it does). If not, add it to the UI state.
2. When a menu button is activated (the moment the button confirms the press, before transitioning state), set `warmthFlashAlpha = 0.18` and start a tween in `menuTweenPool` that drives it to `0.0` over `0.1 s` (`easeOutCubic`).
3. In the menu render pass (Silky overlay layer), if `warmthFlashAlpha > 0.001`, draw a full-screen rectangle filled with `rgba(255, 200, 80, warmthFlashAlpha)` over the entire screen. This must render **above** all UI elements (last draw call before overlay finishes).
4. The flash must complete before the game state transitions — the transition should be triggered from the tween's `onComplete` callback if it wasn't already, so the flash is visible.

## Acceptance

- Press "New Game": a warm gold tint briefly washes the screen, then fades immediately.
- Flash is very subtle (≤20% alpha at peak) — warmth hint, not blinding.
- Flash fires on all 4 menu buttons (New Game, Continue, Settings, Credits).
- Flash does not appear on mere hover — only on press/activation.

**Files:** `src/systems/ui.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0186-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in ui.nim using an already-existing variable and tween pool — just wire up the alpha set + tween on button press and add one full-screen rect draw call in the render pass.
