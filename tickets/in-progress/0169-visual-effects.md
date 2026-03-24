---
id: "0159"
title: "Pip double-jump expanding ring effect"
filename: "0159-pip-double-jump-ring.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

On Pip's mid-air double jump, add an expanding ring particle at her feet and a brief white body flash — layered on top of the existing `emitDoubleJump()` burst (C-03, complete).

**What to do:**

### 1. `emitDoubleJumpRing` proc (`src/systems/particles.nim`)

Create `emitDoubleJumpRing(x, y: float, size: float, color: Color)` using the existing ring particle type (same path as `emitSwitchRing`):
- Ring starts at `size` (Pip's body width ≈ 24px)
- Expands to `3 * size` over lifetime
- Lifetime: 0.25s
- Alpha fades from 0.6 to 0 over lifetime
- Color: Pip's character color (from `src/constants.nim`)

### 2. Pip body flash (`src/systems/renderer.nim`)

Add a `pipFlashTimer: float` field (or a general `charFlashTimer: array[NumChars, float]`) to the renderer or game state. When a double-jump fires for Pip:
- Set `pipFlashTimer = 0.15` (total flash duration)
- In the renderer, when drawing Pip and `pipFlashTimer > 0.05`, draw Pip's body at full white (alpha 1.0 white overlay)
- When `pipFlashTimer <= 0.05`, lerp back to normal color over the remaining 0.05s
- Decrement `pipFlashTimer` by dt each frame; clamp to 0

### 3. Wire the trigger (`src/game.nim`)

At the site where Pip's double-jump activates, call both `emitDoubleJump()` (already exists) and `emitDoubleJumpRing(x, y, PipBodyWidth, pipColor)`.
Also set `pipFlashTimer` to trigger the body flash.

**Coding notes:**
- Do not hardcode Pip's color — reference `src/constants.nim`.
- Constants (ring start/end scale, lifetime, flash duration) use PascalCase.

**Files:** `src/systems/particles.nim`, `src/systems/renderer.nim`, `src/game.nim`

**Testing:** Play as Pip, double-jump mid-air. Verify: expanding pink ring at feet + particle burst (from C-03) + brief white body flash. No ring or flash on ground jump.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0169-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Three-file change but all follow established patterns (ring particle reuses emitSwitchRing, flash is a simple timer/lerp, wiring adds calls at existing trigger site), one attempt expected.
