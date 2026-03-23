**Filename:** 0135-proximity-glow-blending.md

# G-01 · Proximity glow blending

**Area:** limbic-resonance
**Priority:** High

## Background

`src/systems/renderer.nim` renders a 3-pass additive glow halo around each character (fixed radius ~1.8x character size, fixed alpha). Glows don't respond to nearby characters' positions — they overlap additively by accident rather than design. This ticket makes the glow system proximity-aware so togetherness is felt visually.

## What to do

### 1. Add smooth-interpolation fields to `Character` (`src/entities/character.nim`)

Add two fields for lerped glow state:

```nim
glowRadius*: float   # current interpolated scale multiplier (start: 1.8)
glowAlpha*:  float   # current interpolated alpha (start: 0.15)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0135-g-01-proximity-glow-blending

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Touches 2-3 files with well-specified formulas for proximity-based glow scaling, lerp smoothing, and color mixing; moderate integration risk modifying the existing 601-line renderer's 3-pass glow system, but clear specs reduce retry likelihood to one attempt.
