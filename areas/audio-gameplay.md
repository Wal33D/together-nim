# Area D — Audio & Gameplay Polish

**Goal:** Audio evolution and tighter gameplay feel. Build on the new CoreAudio backend and refine the physics.

**Priority:** Medium — D-01 and D-02 depend on A-01 (CoreAudio). D-03 and D-04 are independent.

---

## Current State

**Audio:** `src/systems/audio.nim` (276 lines) — procedural sine wave synthesis with a 16-voice mixer, two-layer ambient music bed, envelope shaping. Currently uses SDL2 audio callbacks (will be replaced by A-01).

**Physics:** `src/systems/physics.nim` (208 lines) — gravity at 980 px/s^2, jump velocity -450 px/s, AABB collision detection and resolution. Per-character ability physics (double jump, glide, wall jump, coyote time, graceful fall).

**Constants:** `src/constants.nim` — physics constants, colors, dimensions, timing values.

**Level data:** `src/entities/level.nim` — level structure (platforms, hazards, exits, buttons, doors). Currently only static platforms.

**Levels:** `src/systems/levels.nim` (374 lines) — all level definitions and loader. 12 levels defined (Acts 1-2).

---

## Tickets

### D-01 · UI sound effects `[medium]`

**Depends on:** A-01 (CoreAudio backend must be in place first)

**What to do:**
- Add new `SoundKind` values to the existing enum: `soundMenuHover`, `soundMenuSelect`, `soundMenuBack`, `soundTransitionSwoosh`
- Procedural synthesis for each:
  - **Menu hover:** 200Hz sine, 15ms duration, fast decay envelope. Subtle click feel.
  - **Menu select:** frequency sweep 400→600Hz over 40ms, linear ramp. Ascending confirmation tone.
  - **Menu back:** frequency sweep 300→200Hz over 40ms, linear ramp. Descending cancel tone.
  - **Transition swoosh:** white noise (random samples) with bandpass filter sweep (center frequency 800→200Hz over 200ms), decay envelope. Whoosh feel.
- Wire up sounds to UI events in `src/systems/ui.nim`:
  - `playSound(soundMenuHover)` on menu item focus change
  - `playSound(soundMenuSelect)` on menu item activation
  - `playSound(soundMenuBack)` on Escape/back
  - `playSound(soundTransitionSwoosh)` on level transition fade-out (B-06)

**Files:** `src/systems/audio.nim`, `src/systems/ui.nim`

**Testing:** Navigate menus, verify each interaction produces a distinct sound. Verify sounds are clean (no clicks/pops).

---

### D-02 · Per-act tonal palettes `[medium]`

**Depends on:** A-01 (CoreAudio backend must be in place first)

**What to do:**
- The existing ambient music system uses base frequencies for its two-layer bed. Parameterize these per act:
  - **Act 1 (Awakening):** C major — base notes C4 (261.6Hz), E4, G4. Warm, simple intervals.
  - **Act 2 (Belonging):** F major — base notes F4 (349.2Hz), A4, C5. Flowing, hopeful.
  - **Act 3 (Challenge):** D minor — base notes D4 (293.7Hz), F4, A4. Tense, uncertain.
  - **Act 4 (Separation):** A minor — base notes A3 (220.0Hz), C4, E4. Melancholy, deeper.
  - **Act 5 (Transcendence):** C major → open fifth — C4, G4. Resolving, spacious.
- Store tonal palette data in `src/constants.nim` as arrays of frequencies per act
- On level load, look up the act number and pass the tonal palette to the music system
- Transition between palettes: when crossing act boundaries, crossfade over 2-3 seconds (fade old palette out, new palette in)

**Files:** `src/systems/audio.nim`, `src/constants.nim`

**Testing:** Play through levels in different acts, verify music tone changes. Cross an act boundary, verify smooth crossfade.

---

### D-03 · Control curve tuning `[medium]`

No dependencies.

**What to do:**
- Review current movement physics. The spec suggests acceleration may be instant (velocity jumps to max immediately).
- Add acceleration ramp: horizontal velocity ramps from 0 to max over 0.08s (~5 frames at 60fps). Use linear interpolation or ease-in.
  - Ground acceleration: `maxSpeed / 0.08` per second
  - Deceleration: `maxSpeed / 0.05` per second (slightly snappier stop than start)
  - Air control: 60% of ground acceleration (allows steering but feels floaty)
- Add these as named constants in `src/constants.nim`:
  - `GroundAccelTime = 0.08`
  - `GroundDecelTime = 0.05`
  - `AirControlFactor = 0.6`
- Modify `src/systems/physics.nim` horizontal movement to use acceleration instead of instant velocity:
  ```
  if input_direction != 0:
    velocity.x += input_direction * accel * dt  # accelerate toward max
    velocity.x = clamp(velocity.x, -maxSpeed, maxSpeed)
  else:
    velocity.x = moveToward(velocity.x, 0, decel * dt)  # decelerate to stop
  ```
- Test with all characters — ensure each character's movement still feels distinct

**Files:** `src/systems/physics.nim`, `src/constants.nim`

**Testing:** `make test` for physics tests. Manual feel test: run, stop, change direction mid-air. Movement should feel responsive but not twitchy.

---

### D-04 · Moving platforms `[medium]`

No dependencies.

**What to do:**
- Add `MovingPlatform` type to `src/entities/level.nim`:
  ```nim
  MovingPlatform* = object
    rect*: Rect          # current AABB (from bumpy)
    waypoints*: seq[Vec2] # positions to move between
    speed*: float         # px/s
    currentWaypoint*: int
    progress*: float      # 0.0-1.0 between current and next waypoint
  ```
- Motion: sinusoidal interpolation between waypoints (`sin` ease for smooth acceleration/deceleration at endpoints). `progress += dt * speed / distance`. On reaching 1.0, advance to next waypoint (loop or ping-pong).
- Physics integration in `src/systems/physics.nim`:
  - Moving platforms participate in AABB collision like static platforms
  - When a character stands on a moving platform (resolved collision from above), add the platform's velocity to the character's position each frame ("riding" the platform)
  - Detect "standing on" via collision normal pointing upward
- Visual: render moving platforms with a subtle directional indicator (e.g., thin lines/dots along the travel path) in `src/systems/renderer.nim`
- Add `movingPlatforms: seq[MovingPlatform]` to the level type
- Update `src/systems/levels.nim`: moving platforms are introduced in Act 3 (levels 13+). For now, add 1-2 test moving platforms to an existing level (level 12 or a test level) to validate the implementation.

**Files:** `src/entities/level.nim`, `src/systems/physics.nim`, `src/systems/levels.nim`, `src/systems/renderer.nim`

**Testing:** `make test` — add a unit test that a character standing on a moving platform moves with it. Manual: ride a moving platform, verify smooth motion and correct physics.

---

## Dependency Graph

```
A-01 (CoreAudio) ──┬── D-01 (UI sounds)
                   └── D-02 (Tonal palettes)

D-03 (Control curves) — no deps
D-04 (Moving platforms) — no deps
```

D-03 and D-04 can start immediately. D-01 and D-02 must wait for A-01.

## Cross-Area Dependencies

- **D-01** (UI sounds) enhances **B-02** (menu entrance), **B-05** (pause menu), **B-06** (level transitions), and **B-08** (level select) with audio feedback. The UI tickets work without sound; D-01 adds the polish layer.
- **D-02** (tonal palettes) pairs with **C-10** (ambient lighting overlay) — both create per-act atmosphere. They're independent but complement each other.
- **D-04** (moving platforms) introduces a new entity type that **C-05** (button shimmer) and future level design tickets will build on.

## Technical Notes

- The existing audio system's `SoundKind` enum is the extension point for D-01. Each new sound kind needs a corresponding synthesis case in the audio callback.
- White noise for the swoosh sound (D-01) is just random sample values in [-1.0, 1.0]. Bandpass can be approximated with a simple one-pole lowpass + highpass chain.
- Control curves (D-03): use `moveToward` helper (lerp toward target by `decel * dt` per frame). This is cleaner than friction multipliers.
- Moving platforms (D-04): the "riding" mechanic is the tricky part. The character must move with the platform even when not pressing any input keys. Apply platform velocity *after* collision resolution, not before.
- Per AGENTS.md, use bumpy's `Rect` type for platform AABBs and vmath's `Vec2` for waypoints.
