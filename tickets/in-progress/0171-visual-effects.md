---
id: "0161"
title: "Pressure plate visual depress and color feedback"
filename: "0161-button-visual-depress.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

Pressure plates should visually depress and change color while a character stands on them, with a smooth spring-back on release.

**What to do:**

### 1. Add `pressedAmount` to button state (`src/entities/level.nim`)

If not already present, add a `pressedAmount: float` field (0.0 = unpressed, 1.0 = fully pressed) to the button/pressure-plate type. This is a value type field — use `float`, not `ref`.

### 2. Animate `pressedAmount` per frame (`src/game.nim`)

Each frame for every button:
- If button is pressed (`button.pressed == true`): lerp `pressedAmount` toward 1.0 at rate `15.0 * dt`
- If not pressed: lerp `pressedAmount` toward 0.0 at rate `10.0 * dt` (slightly slower spring-back)
- Use `lerp(pressedAmount, target, rate)` — do not snap.

### 3. Render depress effect (`src/systems/renderer.nim`)

When drawing a pressure plate:
- **Vertical offset:** draw the plate `pressedAmount * 2px` lower than its rest position (visual press into ground).
  - Bruno-only (weight-sensitive) plates: offset = `pressedAmount * 3px`.
- **Color:** `chroma.lighten(baseColor, pressedAmount * 0.15)` — brightens toward saturated when pressed.
- **Highlight line:** when `pressedAmount > 0.1`, draw a 1px horizontal line along the top edge of the plate in `rgba(255, 255, 255, int(0.3 * pressedAmount * 255))` (white catch-light).

**Coding notes:**
- Constants (depress pixels, lerp rate, lighten amount) use PascalCase at the top of the renderer file.
- Use `chroma` `lighten()` for the color shift.
- Do not use `boxy` additive blending for the highlight line — `BlendMode.Blend` is sufficient.

**Files:** `src/systems/renderer.nim`, `src/entities/level.nim`, `src/game.nim`

**Testing:**
- Stand on a standard pressure plate — verify 2px visual depress and color brighten.
- Step off — plate springs back smoothly (not instantly).
- Bruno on a weight-sensitive plate — 3px depress, visually heavier.
- Verify no visual pop at state transition edges.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0171-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change with well-specified constants and straightforward lerp/render logic — adding a float field, per-frame interpolation, and three visual effects (offset, color lighten, highlight line) — one attempt expected.
