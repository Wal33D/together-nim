# Area C — Visual Effects & Particle Juice

**Goal:** Every interaction has visual feedback. The game should feel alive.

**Priority:** High — core effects complete. Remaining work: C-02 (parallax depth), C-08b (shake presets), plus v1.0 polish tickets C-11 through C-17.

---

## Current State

**Particle system:** `src/systems/particles.nim` (328 lines) — comprehensive system with 14 emission types covering jumps, double jumps, landings, deaths, respawns, wall sparks, button shimmers, exit beckoning, switch rings, and more. Supports standard particles (position, velocity, gravity, homing, fade) and ring particles (expanding outlines). Max 200 particles.

**Renderer:** `src/systems/renderer.nim` (897 lines) — full-featured Boxy-backed renderer with:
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

**Backdrop:** `src/systems/backdrop.nim` (438 lines) — atmospheric parallax backgrounds with base parallax layers.

**Camera:** `src/systems/camera.nim` (211 lines) — smooth-follow with death/win hold beats. Single-shake system with `shakeTimer`, `shakeIntensity`, `shakeOffsetX`, `shakeOffsetY` fields. `triggerShake(intensity, duration)` and `updateShake(dt)` with exponential decay (ShakeDecay=10.0), sine/cosine offset generation.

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

### C-08a · Core screen shake system `[high]` — COMPLETE

`src/systems/camera.nim` has `shakeTimer`, `shakeIntensity`, `shakeOffsetX`, `shakeOffsetY` fields. `triggerShake(cam, intensity, duration)` fires the shake. `updateShake(cam, dt)` computes sine/cosine offsets with exponential decay (ShakeDecay=10.0). Single-shake architecture — one active shake at a time.

**Files:** `src/systems/camera.nim`, `src/systems/screen_effects.nim`

---

### C-08b · Landing and death shake triggers `[high]`

**Depends on:** C-08a

**What exists:** Death shake triggered from game.nim (intensity=4.0, duration=0.3s).

**What's missing — additional shake presets from spec:**
- **Landing shake:** ±2px, 0.1s duration. Triggers on landing from fall exceeding 300 px/s. Bruno's landing shake is ±3px (he's heavy). Pairs with landing squash (B-09b). **Not implemented.**
- **Hazard contact flash-shake:** ±4px, 0.15s duration. Paired with brief red-tinted screen flash (0.05s, 15% alpha red overlay). Fires on spike contact just before death. **Not implemented.**
- **Button activation rumble:** ±1px, 0.08s duration. Tiny, almost subliminal. Confirms the button registered. **Not implemented.**
- **Death shake tuning:** Current ±4px, 0.3s — spec says ±6px, 0.25s. Don't shake during respawn animation.
- **Multi-shake support:** Spec says multiple shakes blend additively (cap ±12px). Current system is single-shake only. Needs a small seq of active shakes (max 4).

**Implementation notes:** Core infrastructure is solid. Adding presets means: (1) calling `triggerShake` with different intensity/duration from landing, hazard, and button events in game.nim/physics.nim, (2) upgrading to support additive blending of concurrent shakes (replace single shake fields with `seq[Shake]`, max 4, sum offsets, cap at ±12px).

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

### C-11 · Universal landing dust puffs `[medium]`

No dependencies.

**Context:** The spec notes that landing dust puff particles exist for some characters but not all. All 6 characters should emit dust on landing for visual consistency.

**What to do:**
- Audit `emitLanding()` call sites in `src/game.nim` and `src/systems/physics.nim` to verify it fires for every character on ground contact after falling
- If the emission is conditional on character type or only wired for certain characters, remove the condition — all characters land and all should puff
- Ensure emission intensity scales with fall velocity: short falls = 3-4 particles, hard falls = 6-8 particles
- Bruno's landing dust should be larger particles (wider spread, slightly longer life) to reflect his weight
- Pip's landing dust should be smaller and lighter (fewer particles, shorter life)
- Particle color: muted version of character color mixed with warm gray (Chroma `mix(charColor, gray, 0.5)`)

**Files:** `src/systems/particles.nim`, `src/game.nim` or `src/systems/physics.nim` (wherever landing events are detected)

**Testing:** Drop each of the 6 characters from a height. All should produce dust. Bruno's dust visibly larger than Pip's.

---

### C-20 · Directional landing dust `[medium]`

No dependencies.

**Context:** Landing dust particles currently emit symmetrically downward. The spec calls for directional bias based on horizontal movement, making landings feel dynamic — a character running and landing kicks up dust behind them.

**What to do:**
- Modify `emitLanding()` (or the landing dust emission) to bias particle velocities by the character's horizontal movement at landing:
  - If moving right on landing: particles fan rightward — velocity bias up to +30° offset from the default downward arc
  - If moving left: fan leftward with the same magnitude
  - If landing with no horizontal velocity: symmetric downward fan (current behavior)
  - Bias angle proportional to horizontal speed: `biasAngle = 30.0 * (abs(vx) / maxSpeed)` degrees
- Applies to all characters equally (directional bias is universal, not character-specific)
- Layers with C-11 (universal landing dust) — C-11 ensures all characters emit dust, C-20 adds directionality

**Files:** `src/systems/particles.nim`

**Testing:** Run a character and land — dust fans in the movement direction. Land from a straight fall — dust is symmetric. Fast horizontal landing = strong directional bias.

---

### C-21 · Scaled impact effects `[medium]`

No dependencies.

**Context:** Dust and splash particle effects should scale with fall distance, not just fall velocity. Track where the fall started to compute total distance fallen.

**What to do:**
- Track `fallStartY: float` per character (set when the character leaves the ground — transitions from grounded to airborne)
- On landing, compute fall distance: `fallDist = abs(char.y - char.fallStartY)`
- Three impact tiers:
  - **Short falls (<80px):** small puff — 4 particles, low velocity (40-60 px/s), 0.2s life
  - **Medium falls (80-200px):** standard burst — 8 particles, medium velocity (80-120 px/s), 0.3s life
  - **Long falls (>200px):** big impact cloud — 12-16 particles, high velocity spread (100-180 px/s), 0.5s life, 1.5x particle size
- **Bruno:** effects are 1.3x scale at all tiers (particle count, velocity, size — he's heavy)
- **Pip:** effects are 0.7x scale at all tiers (she's light)
- Add `fallStartY: float` field to `Character` type
- Pairs with screen shake (C-08b) and landing squash (B-09b) for maximum impact feel at the long-fall tier

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim` (track fallStartY), `src/entities/character.nim` (new field)

**Testing:** Fall from a short height — small puff. Fall from medium height — standard burst. Fall from a tall platform — big impact cloud with larger particles. Bruno's impact visibly larger than Pip's at the same height.

---

### C-12 · Pip double-jump ring effect `[medium]`

No dependencies.

**Context:** Pip's double jump has a particle burst (C-03 `emitDoubleJump()`), but the spec calls for an additional expanding ring/flash visual — a clear visual signal that the double-jump ability was used.

**What to do:**
- On Pip's mid-air double-jump activation, emit an expanding ring particle centered at Pip's feet:
  - Ring starts at Pip's width (24px), expands to 3x over 0.25s
  - Color: Pip's pink (#FF6B9D) at 0.6 alpha, fading to 0 over lifetime
  - Use the existing ring particle system (`emitSwitchRing` pattern) — create `emitDoubleJumpRing(x, y, size, color)`
- Additionally, a brief white flash overlay on Pip only (not screen-wide): brighten Pip's body to white for 0.05s, then ease back to normal over 0.1s
- This layers on top of the existing `emitDoubleJump()` particle burst — both fire together

**Files:** `src/systems/particles.nim` (new `emitDoubleJumpRing` proc), `src/systems/renderer.nim` (brief flash on Pip), `src/game.nim` (wire trigger on double-jump)

**Testing:** Play as Pip, double-jump mid-air. Verify: expanding pink ring at feet + particle burst + brief body flash.

---

### C-13 · Luca glide shimmer trail `[medium]`

No dependencies.

**Context:** When Luca is floating/gliding (holding jump while falling), a shimmer trail should follow behind, visually communicating the glide ability.

**What to do:**
- While Luca's glide is active (ability == floatAbility, holding jump, vy > 0 and capped):
  - Emit 1 shimmer particle every 0.08s from Luca's center-top
  - Particle: tiny (2-3px), Luca's yellow (#FFD93D) with white tint, alpha 0.5 fading to 0
  - Velocity: slight upward drift (-20 px/s vy) with gentle horizontal sine wave (±15px amplitude, 2s period)
  - Life: 0.6s
  - Gravity: 0 (floats in place like Luca)
- Create `emitGlideShimmer(x, y, color)` proc in particles.nim
- Call from physics.nim or game.nim where Luca's glide state is detected (same place that caps fall speed)

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim` or `src/game.nim`

**Testing:** Play as Luca, hold jump while falling. Verify: sparkle trail appears behind Luca, stops when landing or releasing jump.

---

### C-14 · Button/plate visual depress and color feedback `[medium]`

No dependencies.

**Context:** Pressure plates should visually respond when a character stands on them — not just trigger particles (C-05), but the plate itself should animate.

**What to do:**
- In the renderer, when a button/pressure plate is activated (button.pressed == true):
  - Draw the plate 2px lower than its rest position (visual depress into the ground)
  - Shift the plate color from its default to a brighter, more saturated version via Chroma `lighten(0.15)`
  - Add a thin highlight line (1px) along the top edge in white at 0.3 alpha (catch light from being pressed down)
- When the plate deactivates (character steps off):
  - Animate back to rest position over 0.1s (spring back)
  - Color returns to default over 0.15s
- Weight-sensitive plates (Bruno-only) should have a distinct visual: slightly different default color (darker) and a heavier depress (3px instead of 2px) when Bruno activates them
- Store `pressedAmount: float` on button state for smooth interpolation (lerp at 15.0 * dt)

**Files:** `src/systems/renderer.nim`, `src/entities/level.nim` (add `pressedAmount` float field to button type if not present), `src/game.nim` (update `pressedAmount` per frame)

**Testing:** Stand on a pressure plate — verify visual depress and color brighten. Step off — verify spring back. Bruno on weight-sensitive plate — verify heavier depress.

---

### C-15 · Moving platform rumble particles `[low]`

**Depends on:** D-04 (moving platforms — mostly complete)

**Context:** Moving platforms should emit subtle vibration particles along their edges during motion, communicating mechanical movement.

**What to do:**
- While a moving platform is in motion (velocity != 0):
  - Emit 1 particle every 0.15s from a random position along the platform's top edge
  - Particle: tiny (1-2px), warm gray (#888888) at 0.3 alpha, fading to 0
  - Velocity: slight upward drift (-10 to -20 px/s vy), random horizontal scatter (±20 px/s vx)
  - Life: 0.3s
  - No gravity (float away briefly then vanish)
- When platform changes direction at a waypoint: brief burst of 4-5 particles (direction change "puff")
- Create `emitPlatformRumble(x, y, width)` proc in particles.nim
- Call from the moving platform update loop in physics.nim

**Files:** `src/systems/particles.nim`, `src/systems/physics.nim`

**Testing:** Observe a moving platform in-game. Verify: subtle dust particles along top edge while moving, small puff on direction reversal.

---

### C-16 · Level start camera overview pan `[medium]`

**Depends on:** C-08a (camera system — complete)

**Context:** On level start, a brief camera overview shows the full level layout before zooming to the characters. This helps the player understand the level geography before playing.

**What to do:**
- On level load (after fade-in begins), before the player gains control:
  - Calculate the level's bounding box from all platforms, exits, and hazards
  - Set camera to show the full level (zoom out to fit entire level in viewport, clamped to a minimum zoom so small levels don't zoom too far out)
  - Hold overview for 1.0s
  - Smooth zoom and pan to the active character over 0.8s (ease-in-out-cubic)
  - Player gains control after zoom completes
- Skip the overview on level restart (death respawn already in level) — only show on first entry
- Add `levelOverviewTimer: float` and `levelOverviewPhase: enum(overview, zooming, done)` to camera or game state
- If the level fits within the normal camera view already (small levels), skip the overview entirely
- Player can press any key during overview to skip (immediately zoom to characters over 0.3s)

**Files:** `src/systems/camera.nim` (overview logic, zoom calculation), `src/game.nim` (trigger on level load, input skip)

**Testing:** Start a large level — verify overview pan showing full layout, then smooth zoom to characters. Restart the same level — no overview. Press a key during overview — skips to characters.

---

### C-17 · Per-act environmental background details `[medium]`

**Depends on:** C-02 (enhanced parallax depth layers)

**Context:** Background visual details that change per act create environmental storytelling — the world evolves as the narrative progresses.

**What to do:**
- Add act-specific atmospheric detail layers to the backdrop system (rendered behind parallax layers or as the slowest parallax layer at 0.1x scroll speed):
  - **Act 1 (Awakening):** Gentle floating clouds — 2-3 soft rectangles with rounded corners, warm amber tint, slow horizontal drift (5 px/s). A feeling of dawn.
  - **Act 2 (Belonging):** Soft rain of tiny dots — sparse, light blue, falling slowly (20 px/s). Occasional puddle reflections on ground plane.
  - **Act 3 (Challenge):** Wind streaks — thin horizontal lines that whip across the screen at varying speeds (50-100 px/s), muted purple. Suggests turbulence.
  - **Act 4 (Separation):** Falling leaf-like shapes — small rectangles that tumble and drift downward (15 px/s), deep indigo. Sparse, melancholy.
  - **Act 5 (Transcendence):** Rising light particles — tiny bright dots drifting upward (10 px/s), prismatic white/gold. Feels hopeful, ethereal.
- Each act's environmental layer fades in/out during act transitions (0.5s crossfade)
- 8-12 environmental elements on screen at a time, recycled when they exit the viewport
- Low alpha (0.15-0.25) to avoid competing with gameplay

**Files:** `src/systems/backdrop.nim`

**Testing:** Play levels in each act. Verify distinct atmospheric elements — clouds in Act 1, rain in Act 2, wind in Act 3, leaves in Act 4, rising light in Act 5.

---

### C-18 · Atmospheric shadow walls `[low]`

No dependencies.

**Context:** Shadow walls are dark, semi-transparent rectangles rendered in the background layer (behind platforms, in front of deep parallax). They have no collision — purely visual. They create depth, framing, and atmosphere, making the playable space feel like a place rather than a set of floating platforms.

**What to do:**
- Add `ShadowWall` type to `src/entities/level.nim`:
  ```
  ShadowWall* = object
    x*, y*: float       # position (top-left)
    width*, height*: float
    alpha*: float       # 0.15-0.30 depending on depth
  ```
- Add `shadowWalls*: seq[ShadowWall]` field to the `Level` type
- **Rendering:** In `src/systems/render_backend.nim` or `src/systems/renderer.nim`, render shadow walls in the background pass (after parallax layers, before platforms):
  - Draw each shadow wall as a filled rectangle in a dark shade
  - Per-act tinting via Chroma:
    - Act 1 (Awakening): warm brown (#3D2B1F)
    - Act 2 (Belonging): cool blue (#1A2B3C)
    - Act 3 (Challenge): purple-gray (#2D1F3D)
    - Act 4 (Separation): deep indigo (#1A1A3D)
    - Act 5 (Transcendence): soft white-gray (#E8E8F0)
  - Apply the shadow wall's alpha (designer-specified per wall, 0.15-0.30 range)
  - Shadow walls parallax slightly (0.2x scroll speed) to create depth relative to the platform layer (1.0x)
- **Level design usage:** Level designers place shadow walls to:
  - Frame the playable space (tall shadow walls flanking the level)
  - Create atmospheric alcoves (recesses behind platforms)
  - Add visual weight to backgrounds (large shadow blocks suggesting distant structures)
  - 3-6 shadow walls per level is typical
- Place shadow walls in a selection of Act 2-5 levels (Act 1 keeps things simple)

**Files:** `src/entities/level.nim` (new type + field), `src/systems/renderer.nim` or `src/systems/render_backend.nim` (rendering), `src/systems/levels.nim` (place shadow walls in level definitions)

**Testing:** Add shadow walls to a test level. Verify: dark rectangles visible behind platforms, correct act tinting, slight parallax offset from platforms. No collision with characters.

---

### C-19 · Lens flare and warm light sources `[low]`

No dependencies.

**Context:** Point lights add warmth and inviting atmosphere. They make the world feel lit and lived-in without affecting gameplay. Optional lens flare creates cinematic polish.

**What to do:**
- Add `LightSource` type to `src/entities/level.nim`:
  ```
  LightSource* = object
    x*, y*: float        # center position
    color*: string       # hex color (e.g., "#FFD700")
    radius*: float       # glow radius in pixels (40-120 typical)
    intensity*: float    # 0.0-1.0
  ```
- Add `lightSources*: seq[LightSource]` field to the `Level` type
- **Rendering:** In `src/systems/renderer.nim`, render light sources after platforms and before characters:
  - Draw each light as a soft radial gradient (3-4 concentric circles with decreasing alpha):
    - Inner circle: full `intensity` alpha, radius * 0.3
    - Mid circle: 0.5 * intensity, radius * 0.6
    - Outer circle: 0.15 * intensity, full radius
  - Use additive blending (`BlendMode.Add`) for warm, non-occluding light
  - Subtle animated flicker: `effectiveIntensity = intensity * (1.0 + 0.05 * sin(time * flickerFreq))` where `flickerFreq` is randomized per light (2-5 Hz range, seeded from light index for determinism)
- **Optional lens flare:** When a light source is near the screen edge (within 15% of viewport boundary):
  - Render 2-3 small hexagonal bokeh shapes (approximate with small rects rotated 30 degrees) trailing toward screen center
  - 15-20% alpha, light source color mixed with white
  - Bokeh positions: interpolate from light position toward screen center at 30%, 50%, 70% distance
  - Only visible when the light is actually near the edge — disappears as camera moves
- **Performance:** 4-6 light sources per level maximum. Each light is 3-4 draw calls (concentric circles). Lens flare adds 2-3 more draws for edge lights only.
- **Level placement:** Place warm light sources near exits (beckoning), near safe rest areas, and at scenic points. Use gold/amber in early acts, cooler tones in Act 4, prismatic white in Act 5.

**Files:** `src/entities/level.nim` (new type + field), `src/systems/renderer.nim` (light rendering, lens flare), `src/systems/levels.nim` (place lights in level definitions)

**Testing:** Add light sources to a test level. Verify: soft glowing circles at light positions, correct colors, subtle flicker animation. Pan camera until a light is near the screen edge — verify lens flare bokeh shapes appear. Performance should not drop below 60fps with 6 lights.

---

## Dependency Graph

```
C-01 through C-07, C-09, C-10: all independent, no cross-dependencies.
C-08a (Core shake) ✓ ── C-08b (Shake presets)

C-11 (Universal dust) — no deps
C-12 (Double-jump ring) — no deps
C-13 (Glide shimmer) — no deps
C-14 (Button depress) — no deps
C-15 (Platform rumble) ── D-04 (Moving platforms) ~
C-16 (Camera overview) ── C-08a (Camera system) ✓
C-02 (Parallax depth) ── C-17 (Environmental backgrounds)
C-18 (Shadow walls) — no deps
C-19 (Lens flare/lights) — no deps
C-20 (Directional landing dust) — no deps
C-21 (Scaled impact effects) — no deps
```

**Remaining work:** C-02 (enhanced parallax depth layers), C-08b (landing/hazard/button shake presets + multi-shake), C-11 (universal landing dust), C-12 (Pip double-jump ring), C-13 (Luca glide shimmer), C-14 (button visual depress), C-15 (moving platform rumble), C-16 (level start camera overview), C-17 (per-act environmental backgrounds), C-18 (atmospheric shadow walls), C-19 (lens flare and warm light sources), C-20 (directional landing dust), C-21 (scaled impact effects).

## Cross-Area Dependencies

- **C-01** (character glow, complete) is a prerequisite for **G-01** (proximity glow blending).
- **C-07** (death dissolve, complete) layers on top of **B-06d** (death flash overlay, complete).
- **C-09** (switch flourish, complete) fires on the same event as **B-07** (contextual HUD, complete).
- **C-02** (parallax depth) complements **D-02** (per-act tonal palettes, complete) — both create per-act atmosphere.
- **C-08b** (shake presets) pairs with **B-09b** (squash-stretch landing) — landing shake + landing squash fire together for maximum impact feel.
- **C-11** (universal landing dust) pairs with **B-09b** (landing squash) and **D-06** (velocity-scaled landing sounds) — all three fire on the same landing event.
- **C-12** (Pip double-jump ring) layers on top of existing **C-03** (double-jump particles, complete) and pairs with **D-05** (per-character jump sounds).
- **C-13** (Luca glide shimmer) activates on the same physics state as Luca's fall speed cap in physics.nim.
- **C-14** (button depress) complements **C-05** (button shimmer, complete) — shimmer fires on state change, depress is continuous while pressed.
- **C-16** (camera overview) must integrate with **H-02** (first-meeting moments) — if both would trigger on the same level start, camera overview plays first, then first-meeting intro.
- **C-17** (environmental backgrounds) depends on **C-02** (parallax layers) and aligns with **C-10** (ambient lighting, complete) — both create per-act atmosphere.
- **C-18** (shadow walls) renders in the same background pass as **C-02** (parallax layers) and **C-10** (ambient lighting, complete). Per-act tinting uses the same act-color logic.
- **C-19** (lens flare/lights) renders in the same layer as **C-10** (ambient lighting, complete) — both contribute to atmospheric mood. Light sources complement **C-18** (shadow walls) for depth and framing.
- **C-20** (directional landing dust) layers on top of **C-11** (universal landing dust) — C-11 ensures all characters emit dust, C-20 adds horizontal bias. Both fire on the same landing event.
- **C-21** (scaled impact effects) pairs with **C-08b** (landing shake), **B-09b** (landing squash), and **D-06** (velocity-scaled landing sounds) — all fire at landing. C-21 adds fall-distance-based tiering to particle counts and sizes. The `fallStartY` field on Character is set when leaving ground, same transition point tracked by physics.nim.

## Technical Notes

- The existing particle system supports all needed emission types. New particle effects only require adding new `emit*()` procs.
- Character colors are defined in `src/constants.nim` — particle code references those, not hardcoded hex values.
- Additive blending for glow works via Boxy's `BlendMode.Add`.
- Use `vmath` for velocity/position math, `bumpy` for AABB proximity checks.
- Multi-shake upgrade (C-08b): replace `shakeTimer`/`shakeIntensity` with `shakes: array[4, Shake]` where `Shake = object` has timer, intensity, frequency. Sum all active offsets per frame, clamp to ±12px.
- Ring particles (C-12): reuse the ring particle type from `emitSwitchRing`. Same rendering path, different trigger.
- Shimmer trail (C-13): emission rate (every 0.08s) means ~12 particles per second during glide. Well within the 200-particle budget.
- Button depress (C-14): the `pressedAmount` float must be interpolated per-frame (not snapped), otherwise the visual will pop. Use `lerp` at 15.0 * dt.
- Camera overview (C-16): zoom level = `max(canvasWidth / levelWidth, canvasHeight / levelHeight)`, clamped to `min(1.0, zoomLevel)` so it never zooms in beyond 1:1. The camera's existing smooth-follow logic can be reused for the zoom-to-character phase.
- Environmental backgrounds (C-17): recycle elements when they exit the viewport. Use a fixed-size array (12 slots) to avoid allocations in the render loop.
- Shadow walls (C-18): render at 0.2x parallax scroll speed — slightly behind the platform layer (1.0x) but in front of deep parallax (0.1x). This creates a clear depth ordering: deep parallax → shadow walls → platforms → characters. Use Chroma `mix()` for per-act color tinting.
- Light sources (C-19): additive blending means overlapping lights brighten naturally. The flicker frequency should be seeded per-light (`flickerFreq = 2.0 + float(lightIndex) * 0.7`) for staggered, organic animation. Lens flare bokeh: only render when `abs(lightScreenX - viewportEdge) < viewport * 0.15`.
- Directional dust (C-20): bias angle calculation is a simple rotation offset applied to the particle emission arc. `biasAngle = 30.0 * clamp(abs(vx) / maxSpeed, 0.0, 1.0)` degrees, sign matches movement direction. Apply to each particle's initial velocity angle.
- Scaled impact (C-21): `fallStartY` must be set when grounded transitions to airborne (same frame that `onGround` goes false). Fall distance is more intuitive than fall velocity for tiering — a character falling 200px always gets a big impact regardless of glide/float modifications to velocity. Bruno's 1.3x multiplier applies to particle count (round up), velocity range, and particle size. Pip's 0.7x scales them down.
