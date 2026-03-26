---
id: "0185"
title: "Card hover personality quotes and color brightness pulse"
filename: "0185-menu-card-hover-quotes-color-pulse.md"
area: menu-ui
---

**Area:** menu-ui

## Context

On hover, each character card should display the character's ability name and a one-line personality quote. Additionally, each card's color should pulse ±10% lightness continuously (staggered per card). The data (`CardHoverQuotes`) already exists in `ui.nim` but is not rendered.

## Task

**1. Hover personality quotes (rendered in `renderMenu()`):**

When a card is hovered (or selected via keyboard), render below the card (or as a small tooltip above it, whichever fits the layout):
- Line 1: ability name (e.g., "Double Jump" for Pip)
- Line 2: personality quote:
  - Pip: "What's up there?"
  - Luca: "I was just... floating."
  - Bruno: "I'll hold this."
  - Cara: "Watch me."
  - Felix: "...no rush."
  - Ivy: "Gently, now."

Fade in over 0.1 s using `menuTweenPool`. Small font, warm white color. Must not overlap the button zone.

**2. Card color brightness pulse:**

Each frame, compute a brightness offset for each card using `chroma`:
```nim
let pulse = sin(menuTime * PI + charIndex.float * 0.9) * 0.1  # ±10%
let cardColor = if pulse > 0: lighten(baseColor, pulse) else: darken(baseColor, -pulse)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0185-menu-ui

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change in ui.nim — CardHoverQuotes data already exists, just needs rendering on hover plus a straightforward sine-based color pulse using existing chroma and menuTweenPool infrastructure.
