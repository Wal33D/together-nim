# Character glow rendering

**Area:** visual-effects

Add a soft colored halo behind each character rect. Active characters glow brighter and larger.

## What to do

In `src/systems/renderer.nim`, in the character render loop, draw a glow layer **before** the character body rect:

```nim
let glowScale = if isActive: 2.7 else: 1.8
let glowAlpha = if isActive: 0.25 else: 0.15
let pulse = glowAlpha + 0.05 * sin(time * TWO_PI / 3.0)  # 3s period
let glowW = charW * glowScale
let glowH = charH * glowScale
let glowX = charX - (glowW - charW) / 2.0
let glowY = charY - (glowH - charH) / 2.0
```

Draw the glow rect using the character's color from `src/constants.nim` at `uint8(pulse * 255)` alpha.

If Boxy supports blend modes, use additive blending for the glow pass. Otherwise, draw multiple low-alpha overlapping rects (2–3 passes) to approximate the soft falloff.

Use vmath's Vec2 for position math if needed. Character colors come from constants — do not hardcode hex values.

## Files

`src/systems/renderer.nim`, `src/systems/render_backend.nim` (if blend mode support needed)

## Testing

Visual: all 6 characters have a soft colored halo. The active character's halo is noticeably larger and brighter. Halo intensity slowly pulses (3s period). Switching active character moves the bright glow.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0050-character-glow-rendering

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single render-loop addition in 1-2 files with exact formulas provided in the spec; only risk is checking Boxy blend mode support and falling back to multi-pass rects.
