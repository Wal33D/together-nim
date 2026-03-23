# Area C — Visual Effects & Particle Juice

**Goal:** Every interaction has visual feedback. The game should feel alive.

**Priority:** High — most tickets are now complete. Remaining work is C-02 (parallax depth) and refinement.

---

## Current State

**Particle system:** `src/systems/particles.nim` (289 lines) — comprehensive system with 14 emission types covering jumps, double jumps, landings, deaths, respawns, wall sparks, button shimmers, exit beckoning, switch rings, and more. Supports standard particles (position, velocity, gravity, homing, fade) and ring particles (expanding outlines). Max 200 particles.

**Renderer:** `src/systems/renderer.nim` (601 lines) — full-featured Boxy-backed renderer with:
- Character faces: eyes (sclera + pupils with directional tracking), blink state, mouth (darken by Chroma)
- 3-pass additive glow halo per character (pulsing intensity, dynamic scale, color warming)
- Proximity effects: characters lean toward each other, colors brighten when close (<80px)
- Connection lines between nearby characters
- Death flash (red, 3 cycles) and respawn fade-in
- Per-act ambient lighting overlay with vignette (3 darkening passes at screen edges)
- Active character white border, exit glow, contentment warmth
- Previous character dim overlay (0.3s fade)
- Moving platform waypoint path indicators
- Secret orb rendering (3-layer glow, pulsing alpha)
- Level 30 finale white-out (screenBrightness)

**Render backend:** `src/systems/render_backend.nim` — Boxy wrapper with `BlendMode` enum (None, Blend, Add). Additive blending available and used for glow rendering.

**Backdrop:** `src/systems/backdrop.nim` — atmospheric parallax backgrounds with base parallax layers.

**Camera:** `src/systems/camera.nim` — smooth-follow with death/win hold beats.

**Screen effects:** `src/systems/screen_effects.nim` (51 lines) — flash, vignette, camera shake delegation.

---

## Tickets

### C-01 · Character glow rendering `[high]` — COMPLETE

Each character renders a 3-pass soft color glow halo with additive blending. Active character has brighter/larger glow. Glow intensity pulses via sine modulation. Color warming toward gold based on contentment. Rendered behind character body.

**Files:** `src/systems/renderer.nim`, `src/systems/render_backend.nim`

---

### C-02 · Enhanced parallax depth layers `[high]`

**What to do:**
- Add 2 more parallax layers to each backdrop theme in `src/systems/backdrop.nim`:
  - Mid-ground silhouettes at 0.4x scroll speed: procedurally generated shapes (rectangles of varying heights suggesting trees/columns/rocks) in a dark shade of the act color
  - Near-ground detail at 0.8x scroll speed: small rect clusters (grass tufts/debris) in a slightly lighter shade
- Per-act color palette using Chroma `mix()`:
  - Act 1: warm amber/gold
  - Act 2: soft blue/cyan
  - Act 3: muted purple
  - Act 4: deep indigo
  - Act 5: white/prismatic
- Smooth transitions between act palettes when crossing act boundaries

**Files:** `src/systems/backdrop.nim`

**Testing:** Play through levels in different acts, verify distinct parallax depth and color palettes.

---

### C-03 · Jump burst particles `[medium]` — COMPLETE

On jump: `emitJump()` emits 6-8 particles from character feet in a downward 120-degree arc (pi/3), velocity 80-150 px/s, 0.3s life. On Pip's double jump: `emitDoubleJump()` emits 10 particles with wider 160-degree spread (4*pi/9). Character-colored with white tint.

**Files:** `src/systems/particles.nim`

---

### C-04 · Wall slide spark particles `[medium]` — COMPLETE

`emitWallSpark()` emits 2 yellow spark particles per call from the contact edge during Cara's wall-slide. Position varies based on wall side (left/right of character). Short lifetime, downward drift.

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim`

---

### C-05 · Button activation shimmer `[medium]` — COMPLETE

`emitButtonShimmer()` emits 12 particles in a ring burst (pi/30 spacing) when a pressure plate activates. Color matches button. Particles radiate outward evenly with slight upward bias.

**Files:** `src/systems/particles.nim`, `src/game.nim`

---

### C-06 · Exit beckoning particles `[medium]` — COMPLETE

`emitExitBeckoning()` emits single rising particles from exit zones. Low gravity, upward drift, fade-out tail. Character-colored. Emission rate controlled by proximity detection.

**Files:** `src/systems/particles.nim`

---

### C-07 · Death dissolve and respawn reform `[high]` — COMPLETE

**Death dissolve:** `emitDeathDissolve()` bursts 8-10 particles outward from character position on death. Character-colored, fast outward velocity.

**Respawn reform:** `emitRespawnReform()` spawns 15-20 converging particles from 150px radius toward spawn point using homing. Particles converge and disappear as character reforms.

**Death flash:** Renderer flashes red 3 times then hides character. Respawn fade-in via `respawnAlpha()`.

**Files:** `src/systems/particles.nim`, `src/systems/renderer.nim`, `src/game.nim`

---

### C-08 · Screen shake system `[high]` — PARTIALLY COMPLETE

General-purpose screen shake with intensity presets for different events. Camera offset impulse using damped sine wave for natural decay.

**What exists:** `src/systems/camera.nim` has `shakeTimer`, `shakeIntensity`, `shakeOffsetX`, `shakeOffsetY` fields. `triggerShake(cam, intensity, duration)` proc fires the shake. `updateShake(cam, dt)` computes sine/cosine offsets with decay (ShakeDecay = 10.0). `src/systems/screen_effects.nim` wraps this. Currently only triggered on death (intensity=4.0, duration=0.3s) from game.nim.

**What's missing — additional shake presets from spec:**
- **Death shake:** ±6px, 0.25s duration. Currently ±4px, 0.3s — close but should be tuned. Don't shake during respawn animation.
- **Landing shake:** ±2px, 0.1s duration. Triggers on landing from fall exceeding 300 px/s. Pairs with landing squash (B-09). Bruno's landing shake is ±3px (he's heavy). **Not implemented.**
- **Hazard contact flash-shake:** ±4px, 0.15s duration. Paired with brief red-tinted screen flash (0.05s, 15% alpha red overlay). Fires on spike contact just before death. **Not implemented.**
- **Button activation rumble:** ±1px, 0.08s duration. Tiny, almost subliminal. Confirms the button registered. **Not implemented.**
- Multiple shakes should blend additively but cap at ±12px.

**Implementation notes:** The infrastructure (`triggerShake`, `updateShake`) is solid. Adding presets means: (1) calling `triggerShake` with different intensity/duration from landing, hazard, and button events in game.nim/physics.nim, (2) supporting additive blending of concurrent shakes (current single-shake model may need a small seq of active shakes, max 4).

**Files:** `src/systems/camera.nim`, `src/systems/screen_effects.nim`, `src/game.nim`, `src/systems/physics.nim`

**Testing:** Land from height — verify subtle shake (±2px). Hit a hazard — verify shake + red flash before death. Activate a button — verify tiny rumble. Multiple shakes in quick succession — verify additive but capped.

---

### C-09 · Character switch flourish `[medium]` — COMPLETE

`emitSwitchRing()` spawns a ring particle on the new active character — expanding outline that grows from character size to 2x over lifetime, fading out. Previous character dims to 0.8 brightness over 0.3s. Rendered as rect outline via the ring particle system.

**Files:** `src/systems/renderer.nim`, `src/systems/particles.nim`

---

### C-10 · Ambient lighting overlay `[low]` — COMPLETE

Full-screen overlay rendered after world, before UI. Per-act color tint (warm gold, soft blue, muted purple, deep indigo, white/prismatic) at low alpha. Vignette effect with 3 darkening passes at screen edges.

**Files:** `src/systems/renderer.nim`, `src/systems/render_backend.nim`

---

## Dependency Graph

```
C-01 through C-10: all independent, no cross-dependencies.
```

**Remaining work:** C-02 (enhanced parallax depth layers), C-08 (landing/hazard/button shake presets).

## Cross-Area Dependencies

- **C-01** (character glow, complete) is a prerequisite for **G-01** (proximity glow blending).
- **C-07** (death dissolve, complete) layers on top of **B-06** (level transition flash, complete).
- **C-09** (switch flourish, complete) fires on the same event as **B-07** (contextual HUD, complete).
- **C-02** (parallax depth) complements **D-02** (per-act tonal palettes) — both create per-act atmosphere.
- **C-08** (screen shake, remaining presets) pairs with **B-09** (squash-stretch) — landing shake + landing squash fire together for maximum impact feel.

## Technical Notes

- The existing particle system supports all needed emission types. New particle effects only require adding new `emit*()` procs.
- Character colors are defined in `src/constants.nim` — particle code references those, not hardcoded hex values.
- Additive blending for glow works via Boxy's `BlendMode.Add`.
- Use `vmath` for velocity/position math, `bumpy` for AABB proximity checks.
