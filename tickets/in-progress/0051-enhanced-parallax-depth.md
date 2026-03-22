# Enhanced parallax depth layers

**Area:** visual-effects

Add two new procedurally generated parallax layers to `src/systems/backdrop.nim` for mid-ground and near-ground depth.

## What to do

The existing backdrop system has one parallax layer. Add two more:

### Mid-ground silhouettes (0.4× scroll speed)

Procedurally generated column shapes (rectangles of varying heights suggesting trees/columns/rocks):
- Generate 8–12 silhouette rects per screen width at fixed X positions (seeded per act)
- Heights: random 60–180px, widths: random 20–50px
- Color: `chroma.darken(actColor, 0.4)` — dark shade of the act palette color
- Scroll at 0.4× camera X offset

### Near-ground detail (0.8× scroll speed)

Small rect clusters (grass tufts / debris):
- Generate 20–30 small rects per screen width
- Heights: 4–12px, widths: 6–20px
- Positioned at ground level (bottom 15% of screen)
- Color: slightly lighter than mid-ground: `chroma.lighten(actColor, 0.1)`
- Scroll at 0.8× camera X offset

### Per-act color palette

Use chroma's `mix()` to derive act colors. Define act base colors as constants:
- Act 1: warm amber `(220, 160, 60)`
- Act 2: soft cyan `(80, 160, 200)`
- Act 3: muted purple `(140, 100, 180)`
- Act 4: deep indigo `(60, 60, 160)`
- Act 5: near-white `(220, 220, 240)`

Look up act from current level number (levels 1–6 = Act 1, 7–12 = Act 2, etc.) and apply to both new layers.

### Act boundary transitions

When crossing an act boundary, `mix()` the current and next act's color over a 2s window.

Use chroma for all color operations. Use vmath's Vec2 for any position math.

## Files

`src/systems/backdrop.nim`

## Testing

Visual: play levels in different acts — distinct parallax depth (3 layers of parallax motion), with color changing per act. Cross an act boundary and verify smooth color blend in the background layers.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0051-enhanced-parallax-depth

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change to backdrop.nim but involves procedural generation for two layers, per-act color palette lookup, seeded randomization, and timed act-boundary color transitions — moderate logic density likely completed in one attempt.
