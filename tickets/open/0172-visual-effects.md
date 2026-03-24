---
id: "0162"
title: "Moving platform rumble particles"
filename: "0162-moving-platform-rumble.md"
area: visual-effects
priority: low
status: ready
---

**Area:** visual-effects

Moving platforms emit subtle dust particles along their top edge while in motion and a small puff when reversing direction at a waypoint.

**Depends:** 0156 *(ensure platform motion tracking is stable before adding visual layer)*

**What to do:**

### 1. `emitPlatformRumble` proc (`src/systems/particles.nim`)

Create `emitPlatformRumble(x, y, width: float)`:
- Emit 1 particle from a random position along the top edge: `rx = x + rand(width)`, `ry = y`
- Particle size: 1–2px radius
- Color: warm gray (`#888888` / `rgb(136, 136, 136)`)
- Alpha: 0.3, fading to 0
- Velocity: `vy = -10.0 + rand(-10.0)` (upward drift), `vx = rand(-20.0..20.0)`
- Gravity: 0.0
- Lifetime: 0.3s

### 2. `emitPlatformPuff` proc (`src/systems/particles.nim`)

Create `emitPlatformPuff(x, y, width: float)`:
- Burst of 4–5 particles from the center of the platform top edge
- Same color/alpha/gravity as rumble but shorter life (0.2s), wider scatter (±40 px/s vx)

### 3. Emission in platform update loop (`src/systems/physics.nim`)

For each moving platform per frame:
- Track a `rumbleTimer: float` on platform state (add field if needed).
- While platform velocity magnitude `> 1.0 px/s`: decrement `rumbleTimer` by dt; when `<= 0`, call `emitPlatformRumble` and reset `rumbleTimer = 0.15`.
- When the platform reaches a waypoint and reverses direction: call `emitPlatformPuff` once.

**Coding notes:**
- Use `vmath` for velocity magnitude (`length(vel)`).
- Constants (emission interval, particle count, velocity ranges) use PascalCase.
- Use `std/random` for the random scatter — seed is not critical here.

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim`

**Testing:** Observe a moving platform. Verify subtle dust particles drift upward from the top edge during movement. Verify a small puff appears at the waypoint reversal point.
