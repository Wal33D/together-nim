# Ambient lighting overlay — per-act tint and vignette

**Area:** visual-effects

Render a full-screen ambient overlay after the world but before UI: a per-act color tint plus vignette darkening at edges. This is distinct from the vignette in ticket 0034 (screen effects) — 0034 handles death/flash effects; this ticket handles the always-on atmospheric overlay.

## What to do

### Per-act tint

Define act tint colors as constants:
```nim
const ActTints: array[5, (uint8, uint8, uint8, uint8)] = [
  (255'u8, 200'u8, 100'u8, 20'u8),  # Act 1: warm gold
  (100'u8, 160'u8, 255'u8, 20'u8),  # Act 2: soft blue
  (160'u8, 100'u8, 200'u8, 20'u8),  # Act 3: muted purple
  (60'u8,  60'u8,  140'u8, 26'u8),  # Act 4: deep indigo
  (255'u8, 255'u8, 255'u8, 15'u8),  # Act 5: white/prismatic
]
```

Look up act from current level number (levels 1–6 = Act 1, 7–12 = Act 2, 13–18 = Act 3, 19–24 = Act 4, 25–30 = Act 5).

Draw a full-screen rect with the act tint color and alpha after all world rendering, before UI.

### Vignette

Draw 4 darkening rects (or gradient-approximation rects) at screen edges:
- Each rect is ~100px wide/tall at each edge
- Color: black at increasing alpha — draw multiple overlapping rects at 5–10 alpha each to build up a soft edge
- Target: ~38 alpha (0.15 × 255) at the corner extremes

A simple approximation: draw 3 passes per edge, each 30% narrower and slightly higher alpha. This avoids a shader requirement.

### Rendering order

In `src/systems/renderer.nim`, after all world objects (characters, platforms, particles) but before UI draws:
1. Draw per-act tint overlay (full-screen rect)
2. Draw vignette rects (4 edges)

### Coordinate note

If ticket 0034 (screenEffects.nim) is already implemented and draws a vignette, check for conflict. If so, remove the vignette from 0034's scope and consolidate here.

## Files

`src/systems/renderer.nim`

## Testing

Visual: play levels in each act — subtle color shift visible. Edges of the screen are darker than the center. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0058-ambient-lighting-overlay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file change to renderer.nim with straightforward rect drawing (tint overlay + vignette edge rects), simple act-lookup math, no complex logic or cross-module integration.
