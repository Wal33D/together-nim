---
id: "0099"
filename: "0099-menu-card-breathing-silhouettes.md"
title: "Character card breathing animation and locked silhouettes"
area: menu-ui
---

**Area:** menu-ui

## Goal

Make character cards in the main menu feel alive:
- Each card breathes (±2% scale, 2s sine cycle, staggered phase per card).
- Locked characters render as dark silhouettes with a "?" label instead of their normal card.

## What exists

`src/systems/ui.nim` renders 6 character cards with `menuCardOffsets` entrance animation and `menuCardHoverAlphas` for hover brightening. Cards are positioned in a row near the bottom of the screen.

## What to change

### `src/systems/ui.nim`

1. Add state:
   ```nim
   var
     cardPhases: array[6, float]  # staggered sine phase per card, init at startup

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0099-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change in ui.nim adding a sine-based scale oscillation to existing card rendering and a conditional branch for locked silhouettes — both features build directly on existing menuCardOffsets/menuCardHoverAlphas patterns with no cross-module integration.
