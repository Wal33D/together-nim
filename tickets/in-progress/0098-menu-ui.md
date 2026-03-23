---
id: "0098"
filename: "0098-menu-title-glow-shimmer.md"
title: "Title glow halo with color cycling and shimmer sweep effect"
area: menu-ui
---

**Area:** menu-ui

## Goal

Add two visual effects to the "Together" title on the main menu:
1. A soft color-cycling glow halo behind the text (6 character hues, ~8s full cycle).
2. A shimmer sweep: a white highlight band that travels left-to-right across the title text every 4–5s.

Both effects are rendered in `src/systems/ui.nim` using Silky + Pixie. Use **chroma** for color space math and **pixie** for image compositing.

## Implementation

### State vars

```nim
var
  titleGlowHue: float = 0.0     # 0.0..1.0, wraps — driven by menuTime
  titleShimmerX: float = -1.0   # normalised 0..1, -1 = hidden
  titleShimmerTimer: float = 0.0

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0098-menu-ui

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change in ui.nim with two distinct visual effects; glow hue cycling is straightforward chroma math, but the shimmer sweep requires Pixie image compositing with additive blending which adds moderate complexity and may need minor iteration.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change in ui.nim with two distinct visual effects; glow hue cycling is straightforward chroma math, but the shimmer sweep requires Pixie image compositing with additive blending which adds moderate complexity and may need minor iteration.
