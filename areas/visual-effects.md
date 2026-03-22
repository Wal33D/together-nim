# Area C — Visual Effects & Particle Juice

**Goal:** Every interaction has visual feedback. The game should feel alive.

**Priority:** High — all 10 tickets are independent with no cross-dependencies, making this ideal for parallel work.

---

## Current State

**Particle system:** `src/systems/particles.nim` (95 lines) — basic system supporting landing dust and proximity sparkles. Small and extensible.

**Renderer:** `src/systems/renderer.nim` (238 lines) — renders characters as colored rectangles with squash/stretch. Uses Boxy via `render_backend.nim`.

**Render backend:** `src/systems/render_backend.nim` (146 lines) — Boxy wrapper with color blending, layer management, canvas transforms.

**Backdrop:** `src/systems/backdrop.nim` (227 lines) — atmospheric parallax backgrounds. Currently has base parallax layers.

**Camera:** `src/systems/camera.nim` (181 lines) — smooth-follow with death/win hold beats.

**Atmosphere:** `src/systems/atmosphere.nim` (72 lines) — atmospheric effects overlay.

---

## Tickets

### C-01 · Character glow rendering `[high]`

**What to do:**
- For each character, before drawing the character rect, draw a glow layer:
  - Glow rect: character dimensions scaled by 1.8× (inactive) or 2.7× (active, which is 1.5× of 1.8)
  - Color: character's hex color at ~0.15 alpha (inactive) or ~0.25 alpha (active)
  - Render with additive blend mode if Boxy supports it, otherwise use low-alpha overlay
- Glow intensity pulses: `baseAlpha + 0.05 * sin(time * TWO_PI / 3.0)` (3s period sine)
- Draw glow before character body so it appears behind

**Files:** `src/systems/renderer.nim`, `src/systems/render_backend.nim`

**Testing:** Visual — all characters have soft colored halos. Active character's glow is noticeably larger/brighter.

---

### C-02 · Enhanced parallax depth layers `[high]`

**What to do:**
- Add 2 new parallax layers to `src/systems/backdrop.nim`:
  - Mid-ground silhouettes at 0.4× scroll speed: procedurally generated shapes (rectangles of varying heights suggesting trees/columns/rocks) in a dark shade of the act color
  - Near-ground detail at 0.8× scroll speed: small rect clusters (grass tufts/debris) in a slightly lighter shade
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

### C-03 · Jump burst particles `[medium]`

**What to do:**
- On any character's jump event: emit 6-8 particles from character's foot position (center-bottom)
- Particles fan downward in a 120-degree arc
- Velocity: random 80-150 px/s per particle
- Lifetime: 0.3s with linear fade-out
- Color: character color blended 70/30 with white (slight white tint)
- On double jump (Pip): emit 10 particles with 160-degree spread (wider, more dramatic)
- Particle size: 3-5px rects

**Files:** `src/systems/particles.nim`

**Testing:** Jump with any character, verify downward particle burst. Double-jump with Pip, verify larger burst.

---

### C-04 · Wall slide spark particles `[medium]`

**What to do:**
- Detect wall-slide state: Cara is falling, touching a wall (AABB adjacent to a platform side), and holding toward the wall
- While wall-sliding: emit 2 spark particles per frame from the contact edge (top of contact between Cara and wall)
- Sparks: 2-3px, bright white with slight yellow tint (#FFFFCC), lifetime 0.15s
- Drift: slight downward velocity (matching Cara's slide speed) + small random horizontal scatter
- Need to add a `wallSliding: bool` flag to character state or detect from physics collision data

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim` (expose wall-slide state)

**Testing:** Wall-slide with Cara, verify sparks trail from contact point.

---

### C-05 · Button activation shimmer `[medium]`

**What to do:**
- When a pressure plate transitions from inactive → active: emit 12 particles in a ring burst
- Ring: particles spawn at plate center, velocity radiates outward evenly (30-degree spacing for 12 particles)
- Speed: 60-100 px/s outward, with slight upward bias (+20 px/s Y)
- Color: matches the button/door link color (stored in level data)
- Lifetime: 0.5s with fade-out over final 0.2s
- Particle size: 4-6px
- Do not re-emit while button stays active; only on activation edge

**Files:** `src/systems/particles.nim`, `src/game.nim` (detect activation edge)

**Testing:** Step onto a pressure plate, verify ring burst. Step off and back on, verify it fires again.

---

### C-06 · Exit beckoning particles `[medium]`

**What to do:**
- Each exit zone continuously emits particles:
  - Base rate: 1 particle every 0.3s
  - When any character is within 100px: rate doubles to 1 per 0.15s
- Particle behavior: float upward at 30 px/s, gentle sine drift on X axis (amplitude 10px, period 1.5s)
- Color: matched to the character this exit belongs to
- Lifetime: 2.0s, with alpha fading over the final 0.5s
- Particle size: 3-4px
- Spawn position: random point within exit zone bounds

**Files:** `src/systems/particles.nim`

**Testing:** Approach an exit, verify particles intensify. Walk away, verify they slow down.

---

### C-07 · Death dissolve and respawn reform `[high]`

**What to do:**
- **Death dissolve (0.4s):**
  - On character death, hide the character sprite immediately
  - Spawn 15-20 small rect particles (4-8px each) at the character's position
  - Each particle: character color, random outward velocity (100-250 px/s), subject to gravity (980 px/s^2)
  - Particles fade out over their 0.4s lifetime
- **Respawn reform (0.3s):**
  - After dissolve completes, spawn 15-20 particles at random positions within 150px radius of the spawn point
  - Particles converge toward spawn point using lerp (t^2 acceleration feel)
  - At t=1.0: particles disappear, character sprite appears at spawn point
  - Character is invulnerable during the 0.3s reform animation (skip hazard collision)
- Add `respawning: bool` and `respawnTimer: float` to character state

**Files:** `src/systems/particles.nim`, `src/systems/renderer.nim` (hide character during dissolve/reform), `src/game.nim` (invulnerability during reform)

**Testing:** Die on spikes, verify dissolve burst. Verify reform animation at spawn. Verify invulnerability during reform (walk through spikes if at spawn).

---

### C-08 · Screen shake on death `[medium]`

**What to do:**
- On character death: apply camera offset impulse
- Shake: damped sine wave `offset = amplitude * sin(freq * t) * exp(-decay * t)`
  - Amplitude: 6px
  - Frequency: 30 Hz (fast shake)
  - Decay: 12 (reaches ~5% amplitude by 0.25s)
- Apply as additive offset to camera position in `src/systems/camera.nim`
- Track shake state: `shakeAmplitude`, `shakeTime`, `shaking: bool`
- Do not shake during the respawn reform animation (C-07)
- Shake applies to both X and Y with independent random signs

**Files:** `src/systems/camera.nim`

**Testing:** Die, verify brief screen shake. Verify it doesn't shake during respawn.

---

### C-09 · Character switch flourish `[medium]`

**What to do:**
- On switching active character:
  - New active character: spawn a white flash ring — a rect outline that expands from character size to 2× over 0.2s, alpha fading 1.0→0.0
  - Old active character: tween brightness to 0.8 over 0.3s (dim slightly), using Chroma `darken()`
  - Play `soundCharSwitch` (a short ascending two-tone, defined in audio.nim)
- Ring particle: special particle type that renders as a rect outline rather than a filled rect, expanding over lifetime

**Files:** `src/systems/renderer.nim`, `src/systems/particles.nim`

**Testing:** Switch characters with number keys, verify flash ring on new character and dim on old character.

---

### C-10 · Ambient lighting overlay `[low]`

**What to do:**
- After rendering the world (characters, platforms, particles) but before UI, render a full-screen overlay:
- Overlay is a gradient: center of screen is nearly transparent, edges darken (vignette)
- Tint color per act:
  - Act 1: warm gold `rgba(255, 200, 100, 0.08)`
  - Act 2: soft blue `rgba(100, 160, 255, 0.08)`
  - Act 3: muted purple `rgba(160, 100, 200, 0.08)`
  - Act 4: deep indigo `rgba(60, 60, 140, 0.10)`
  - Act 5: white/prismatic `rgba(255, 255, 255, 0.06)`
- Vignette: additional darkening at screen edges (multiply blend, dark corners at ~0.15 alpha)
- Use Pixie to composite the overlay or Boxy's rect drawing with calculated alpha per region

**Files:** `src/systems/renderer.nim`, `src/systems/render_backend.nim`

**Testing:** Play levels in different acts, verify subtle color tinting and vignette darkening at edges.

---

## Dependency Graph

```
C-01 through C-10: all independent, no cross-dependencies.
```

Every ticket in this area can be worked in parallel. C-07 touches multiple files but is self-contained.

## Cross-Area Dependencies

- **C-07** (death dissolve) layers on top of **B-06** (level transition flash on death). B-06 provides the screen flash; C-07 provides the particle effect. If both are implemented, the death sequence is: screen flash (B-06) + dissolve particles (C-07) + respawn reform (C-07).
- **C-09** (switch flourish) fires on the same event as **B-07** (contextual HUD character strip). Both should trigger simultaneously.
- **C-01** (character glow) uses Boxy's rendering pipeline in `render_backend.nim`. Ensure additive blending doesn't interfere with the backdrop system.

## Technical Notes

- The existing particle system (`particles.nim`, 95 lines) is small. Most tickets here extend it with new particle emitter types. Consider a `ParticleEmitterKind` enum or tagged union to differentiate burst vs continuous vs converging behaviors.
- All particle counts are deliberately small (2-20 per event) to maintain 60fps. No ticket exceeds 20 simultaneous new particles per frame.
- Use `vmath` for velocity/position math. Use `bumpy` for AABB proximity checks (C-06 exit distance).
- Character colors are defined in `src/constants.nim` — reference those, don't hardcode hex values in particle code.
- Additive blending for glow (C-01, C-10): Boxy may or may not support blend modes directly. If not, approximate with multiple low-alpha rect draws.
