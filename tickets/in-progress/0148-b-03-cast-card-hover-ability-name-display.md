**Filename:** 0140-cast-card-hover-ability-name.md

# B-03 · Cast card hover ability name display

**Area:** menu-ui
**Priority:** High

## Background

`renderCastCard` in `src/systems/ui.nim` accepts a `gift` parameter (the ability name string, e.g. `"double jump"`, `"float"`, `"button weight"`) but discards it at line 709: `discard gift`. The spec (B-03) requires showing the ability name on hover alongside the personality quote, so the player learns each character's unique power directly from the card.

Currently on hover only `CardHoverQuotes[idx]` is shown at `pos.y - layout.px(14)`. The ability name is visible in the hero panel at the top of the menu when the card is the spotlight character, but not directly on the card itself.

## What to do

### 1. Remove `discard gift` and render ability name on hover

Replace:
```nim
discard gift

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0148-b-03-cast-card-hover-ability-name-display

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in ui.nim: remove `discard gift` and add one text render call for the ability name alongside the existing hover quote rendering, with all infrastructure already in place.
