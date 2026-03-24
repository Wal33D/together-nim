---
id: "0160"
title: "Luca glide shimmer trail particles"
filename: "0160-luca-glide-shimmer-trail.md"
area: visual-effects
priority: medium
status: ready
---

**Area:** visual-effects

While Luca is actively gliding (fall speed capped, jump held), emit a gentle shimmer trail from her center-top.

**What to do:**

### 1. `emitGlideShimmer` proc (`src/systems/particles.nim`)

Create `emitGlideShimmer(x, y: float, color: Color)`:
- Particle size: 2–3px radius
- Color: `chroma.mix(lucaColor, white, 0.3)` (slight white tint of Luca's yellow)
- Alpha: 0.5, fading to 0 over lifetime
- Velocity: `vy = -20.0` (gentle upward drift); `vx` set to `sin(time * 2 * PI / 2.0) * 15.0` for a sine wave swaying effect (pass a `time` param or use particle birth time)
- Gravity: 0.0
- Lifetime: 0.6s

### 2. Emission rate tracking

Add a `glideShimmerTimer: float` field to the game or character state for Luca. Each frame while Luca's glide is active:
- Decrement `glideShimmerTimer` by dt
- When `glideShimmerTimer <= 0`, call `emitGlideShimmer(luca.x + lucaWidth/2, luca.y, lucaColor)` and reset `glideShimmerTimer = 0.08`
- Stop emitting when Luca lands or releases jump

### 3. Detect glide state

Wire in `src/systems/physics.nim` or `src/game.nim` at the site that caps Luca's fall speed. When the cap is active and jump is held, the glide is active.

**Coding notes:**
- Reference Luca's color from `src/constants.nim`.
- Constants (emission interval 0.08s, drift velocity, sine amplitude, lifetime) use PascalCase.
- Use `vmath` for position math.
- At ~12 particles/s during glide, well within the 200-particle budget.

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim` or `src/game.nim`

**Testing:** Play as Luca, hold jump while falling. Shimmer trail appears and sways gently. Trail stops immediately on landing or on releasing jump.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0170-visual-effects

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Adds a new particle emission proc following 14 existing examples in the well-established particle system, plus timer field and glide-state detection across 2-3 files — straightforward pattern replication with one attempt expected.
