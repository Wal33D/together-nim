# Area D — Audio & Gameplay Polish

**Goal:** Audio evolution and tighter gameplay feel. Build on the CoreAudio backend and refine the physics.

**Priority:** Medium — D-01 and D-02 are complete. D-03 (control curves) and D-04 (moving platforms) remain.

---

## Current State

**Audio:** `src/systems/audio.nim` (589 lines) — procedural sine wave synthesis on CoreAudio (AudioQueue FFI). Features:
- 16-voice effect instance mixer
- Two-layer ambient music bed (base pulse + variation line with pitch scaling)
- `TonalPalette` type with 5 per-act tonal palettes: C major (warm), F major (flowing), D minor (tense), A minor (melancholy), C major open fifth (resolution)
- Crossfading between act palettes (2.5s transition)
- `musicBedPattern()` 8-step ambient loop
- Sound effects: jump, land, death, level complete, character switch, exit reached, menu hover, menu select, menu back, transition swoosh
- Envelope types: flat, decay
- `-d:withAudio` conditional compilation

**Physics:** `src/systems/physics.nim` (345 lines) — gravity at 980 px/s^2, jump velocity -450 px/s, AABB collision detection and resolution. Per-character ability physics (double jump, glide, wall jump, coyote time, graceful fall). Character-character collision pass. Moving platform riding. Wall-slide velocity capping for Cara (vy clamped to 120 px/s).

**Constants:** `src/constants.nim` — physics constants, colors, dimensions, timing values.

**Level data:** `src/entities/level.nim` (77 lines) — level structure with platforms, hazards, exits, buttons, doors, movingPlatforms, starChallenge.

**Levels:** `src/systems/levels.nim` (1,310 lines) — 35 level definitions (30 main campaign + 5 stacking bonus levels). Moving platforms used in several levels (e.g., level 34 "Carried").

---

## Tickets

### D-01 · UI sound effects `[medium]` — COMPLETE

**Depended on:** A-01 (CoreAudio, complete)

UI sound effects implemented as procedural synthesis:
- `soundMenuHover`: click tone
- `soundMenuSelect`: ascending confirmation tone
- `soundMenuBack`: descending cancel tone
- `soundTransitionSwoosh`: bandpass-swept noise whoosh

Wired to UI events in `src/systems/ui.nim`.

**Files:** `src/systems/audio.nim`, `src/systems/ui.nim`

---

### D-02 · Per-act tonal palettes `[medium]` — COMPLETE

**Depended on:** A-01 (CoreAudio, complete)

`TonalPalette` type stores base frequencies per act:
- Act 1 (Awakening): C major — C4 (261.6Hz), E4, G4
- Act 2 (Belonging): F major — F4 (349.2Hz), A4, C5
- Act 3 (Challenge): D minor — D4 (293.7Hz), F4, A4
- Act 4 (Separation): A minor — A3 (220.0Hz), C4, E4
- Act 5 (Transcendence): C major open fifth — C4, G4

Crossfading between palettes over 2.5s on act boundary transitions.

**Files:** `src/systems/audio.nim`, `src/constants.nim`

---

### D-03 · Control curve tuning `[medium]`

No dependencies.

**What to do:**
- Review current movement physics. Add acceleration ramp: horizontal velocity ramps from 0 to max over 0.08s (~5 frames at 60fps).
  - Ground acceleration: `maxSpeed / 0.08` per second
  - Deceleration: `maxSpeed / 0.05` per second (slightly snappier stop than start)
  - Air control: 60% of ground acceleration (allows steering but feels floaty)
- Add named constants in `src/constants.nim`:
  - `GroundAccelTime = 0.08`
  - `GroundDecelTime = 0.05`
  - `AirControlFactor = 0.6`
- Modify horizontal movement in `src/systems/physics.nim` to use acceleration instead of instant velocity:
  ```
  if input_direction != 0:
    velocity.x += input_direction * accel * dt
    velocity.x = clamp(velocity.x, -maxSpeed, maxSpeed)
  else:
    velocity.x = moveToward(velocity.x, 0, decel * dt)
  ```
- Test with all characters — ensure each character's movement still feels distinct

**Files:** `src/systems/physics.nim`, `src/constants.nim`

**Testing:** `make test` for physics tests. Manual feel test: run, stop, change direction mid-air. Movement should feel responsive but not twitchy.

---

### D-04 · Moving platforms `[medium]` — MOSTLY COMPLETE

**What exists:**
- `MovingPlatform` type in `src/entities/level.nim` with waypoints, speed, pingPong, forward fields
- Moving platform rendering in renderer.nim (lighter gray with waypoint path indicators as faded dots)
- Physics integration — characters ride moving platforms (platform velocity added to character position)
- Moving platforms used in level definitions (e.g., level 34 "Carried" has a platform bridging a spike chasm)

**What may remain:**
- Verify sinusoidal interpolation between waypoints (smooth acceleration/deceleration at endpoints)
- Verify collision resolution treats moving platforms identically to static platforms
- Verify riding detection via collision normal pointing upward
- Test edge cases: character jumping off moving platform, platform reversing while character stands on it

**Files:** `src/entities/level.nim`, `src/systems/physics.nim`, `src/systems/levels.nim`, `src/systems/renderer.nim`

**Testing:** Ride a moving platform in-game, verify smooth motion, correct physics, and visual waypoint indicators.

---

## Dependency Graph

```
A-01 (CoreAudio) ✓ ──┬── D-01 (UI sounds) ✓
                      └── D-02 (Tonal palettes) ✓

D-03 (Control curves) — no deps
D-04 (Moving platforms) ~ — mostly complete
```

**Remaining work:** D-03 (control curve tuning), D-04 (verification and polish).

## Cross-Area Dependencies

- **D-01** (complete) enhances **B-02** (menu), **B-05** (pause, complete), **B-06** (transitions, complete), **B-08** (level select) with audio feedback.
- **D-02** (complete) pairs with **C-10** (ambient lighting, complete) — both create per-act atmosphere.
- **D-04** (moving platforms, mostly complete) introduces an entity type used by **H-06** (Acts 3-5 difficulty design) level definitions. Moving platforms appear in campaign levels.
- **D-04** is a dependency for **H-06** — levels that use moving platforms depend on correct platform physics.

## Technical Notes

- The audio system's `SoundKind` enum is the extension point for new sounds. Each kind maps to a synthesis case in the callback.
- Control curves (D-03): use `moveToward` helper. This is cleaner than friction multipliers.
- Moving platforms (D-04): the "riding" mechanic must apply platform velocity *after* collision resolution, not before.
- Per AGENTS.md, use bumpy's `Rect` type for platform AABBs and vmath's `Vec2` for waypoints.
