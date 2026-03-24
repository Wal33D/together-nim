---
id: "0182"
title: "Locked character silhouettes with ? mark in menu ribbon"
filename: "0182-menu-ribbon-locked-silhouettes.md"
area: menu-ui
---

**Area:** menu-ui

## Context

All 6 character cards appear in the menu ribbon. Characters that are not yet unlocked should show as a dark silhouette with a centered "?" instead of their name and colored glow. They must not be interactive.

## Task

In `src/systems/ui.nim`, inside the character ribbon rendering section of `renderMenu()`:

1. For each of the 6 cards, check whether the character is unlocked. Use save data — a character is unlocked if any level in their act has been completed (`save.levelCompleted(actFirstLevel + i)`), or define an `isCharUnlocked(charIndex: int, save: SaveData): bool` helper in `src/systems/save.nim`.
2. **Locked card rendering:**
   - Draw the card rectangle filled with `rgba(40, 40, 40, 200)` (dark silhouette).
   - Render a centered "?" in dim gray text instead of the character name.
   - Do not apply breathing scale animation or glow to locked cards.
   - Skip locked cards in keyboard/mouse hover detection.
3. **Unlocked card rendering:** existing bright treatment unchanged.
4. Pass the active `SaveData` into `renderMenu()` (it is already accessible via `game.saveData` or equivalent).

## Acceptance

- Fresh save (no progress): all 6 cards show dark silhouette with "?".
- After completing Act 1 levels, Act 1 characters show bright and interactive.
- Locked cards are visually dim and do not respond to hover or keyboard selection.

**Files:** `src/systems/ui.nim`, `src/systems/save.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0182-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (ui.nim and save.nim) with straightforward conditional rendering logic and a small helper function, but requires careful integration with existing menu ribbon rendering and save data flow.
