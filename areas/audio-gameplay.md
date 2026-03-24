# Area D — Audio & Gameplay Polish

**Goal:** Audio evolution and tighter gameplay feel. Build on the CoreAudio backend and refine the physics.

**Priority:** Medium — D-01 and D-02 are complete. D-03 (control curves) and D-04 (moving platforms) remain from the original plan. v1.0 polish adds D-05 through D-12 for comprehensive audio coverage.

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

### D-05 · Per-character jump sounds `[medium]`

**Depends on:** A-01 (CoreAudio — complete)

**Context:** Currently there is a single `soundJump` effect. Each character should have a unique jump sound that reflects their size and personality.

**What to do:**
- Replace the single `soundJump` with per-character variants in `src/systems/audio.nim`:
  - **Pip (small, curious):** high-pitched chirp — 600Hz base, short 30ms sweep up to 800Hz. Bright and quick.
  - **Luca (dreamy, floaty):** soft airy whoosh — 350Hz base with gentle 50ms rise, lower amplitude. Whispered.
  - **Bruno (heavy, strong):** deep thud — 150Hz base, 40ms, slight downward sweep. Weighty.
  - **Cara (nimble, climber):** sharp click — 500Hz, very short 20ms, crisp attack. Athletic.
  - **Felix (patient):** mellow tone — 300Hz, 35ms, flat envelope. Unhurried.
  - **Ivy (graceful):** gentle bell — 440Hz with harmonic at 880Hz (octave), 45ms, soft decay. Elegant.
- Add `SoundKind` variants: `soundJumpPip`, `soundJumpLuca`, `soundJumpBruno`, `soundJumpCara`, `soundJumpFelix`, `soundJumpIvy`
- Wire character-specific jump sounds in game.nim where jump events are triggered — pass character ability or index to determine which sound
- Pip's double-jump: same sound but pitched up 20% (multiply frequency by 1.2)

**Files:** `src/systems/audio.nim` (new sound synthesis cases), `src/game.nim` or `src/systems/physics.nim` (wire per-character)

**Testing:** Jump with each character. Verify distinct sounds — Pip bright and high, Bruno deep and heavy, etc.

---

### D-06 · Velocity-scaled landing sounds `[medium]`

**Depends on:** A-01 (CoreAudio — complete)

**Context:** Currently `soundLand` plays at fixed intensity. Landing from a great height should sound heavier than a short hop.

**What to do:**
- Modify the landing sound to scale with fall velocity at the moment of ground contact:
  - Capture `abs(vy)` at the frame of landing (before velocity is zeroed)
  - **Threshold:** no sound below 100 px/s fall speed (short hops are silent)
  - **Scaling:** `intensity = clamp((abs(vy) - 100) / 400, 0.0, 1.0)` — linear ramp from 100 to 500 px/s
  - **Frequency:** base 180Hz + 60Hz * intensity (harder landing = slightly higher pitch due to impact compression)
  - **Duration:** 30ms + 20ms * intensity (harder landing = longer resonance)
  - **Amplitude:** 0.3 + 0.5 * intensity
- Bruno's landing: multiply amplitude by 1.3 and subtract 30Hz from base frequency (heavier, deeper)
- Pip's landing: multiply amplitude by 0.7 (lighter)
- Pass the fall velocity to the sound system: add `playLandingSound(velocity: float, characterAbility: Ability)` proc

**Files:** `src/systems/audio.nim`, `src/game.nim` or `src/systems/physics.nim` (capture velocity at landing moment)

**Testing:** Fall from different heights. Short hop = no sound. Medium fall = soft thud. High fall = solid impact. Bruno noticeably heavier than Pip.

---

### D-07 · Musical menu hover notes `[low]`

**Depends on:** D-01 (UI sounds — complete)

**Context:** The existing menu hover sound is a generic click. Each menu button should play a different musical note when focused/hovered, creating a pleasant scale as the player navigates.

**What to do:**
- Replace the generic `soundMenuHover` with per-button hover notes:
  - Button 0 (New Game): C4 (261.6Hz)
  - Button 1 (Continue): E4 (329.6Hz)
  - Button 2 (Level Select): G4 (392.0Hz)
  - Button 3 (Settings): A4 (440.0Hz)
  - Button 4 (Credits): C5 (523.3Hz)
- Each note: sine wave with soft attack (5ms fade-in), 80ms sustain, 40ms decay. Amplitude 0.15 — gentle, not intrusive.
- Add `playMenuHoverNote(buttonIndex: int)` proc to audio.nim
- Wire in ui.nim where `soundMenuHover` is currently called — pass the button index
- Pause menu buttons use the same scale starting from the appropriate offset

**Files:** `src/systems/audio.nim`, `src/systems/ui.nim`

**Testing:** Navigate menu with keyboard. Each button hover plays a different note. Moving up and down the menu creates a pleasant ascending/descending scale.

---

### D-08 · Level complete act-themed fanfare `[medium]`

**Depends on:** D-02 (per-act tonal palettes — complete)

**Context:** The existing `soundLevelComplete` is a fixed ascending arpeggio (300-400-500-600 Hz). It should incorporate the current act's tonal palette for emotional coherence.

**What to do:**
- Replace the fixed arpeggio with an act-palette-aware fanfare:
  - Use the current act's `TonalPalette` base frequencies
  - Play a 4-note ascending pattern using the palette's root, third, fifth, and octave
  - Example for Act 1 (C major): C4 → E4 → G4 → C5
  - Example for Act 4 (A minor): A3 → C4 → E4 → A4
  - Timing: 80ms per note with 20ms overlap (legato feel), total ~300ms
  - Each note: triangle wave (warmer than sine), 80ms decay envelope
  - Final note holds slightly longer (120ms) with gentle vibrato (±3Hz at 6Hz rate)
- Add amplitude swell: each note slightly louder than the previous (0.12, 0.15, 0.18, 0.22)
- The fanfare should feel celebratory but brief — the level is won, not the game

**Files:** `src/systems/audio.nim`

**Testing:** Complete a level in each act. Verify fanfare uses different notes per act. Act 1 warm and bright, Act 4 melancholy, Act 5 triumphant.

---

### D-09 · Act transition musical stinger `[medium]`

**Depends on:** D-02 (per-act tonal palettes — complete)

**Context:** When crossing an act boundary (the act title card from B-06c), a brief dramatic audio stinger should mark the transition.

**What to do:**
- On act transition (when `actTitle` game state is entered):
  - Fade out current ambient music over 0.3s
  - Play a stinger using the NEW act's tonal palette:
    - Two sustained notes: root and fifth of the new palette, played simultaneously
    - Duration: 0.8s with 0.3s decay tail
    - Waveform: mix of sine (70%) and triangle (30%) for richness
    - Amplitude: 0.20 — present but not jarring
    - Slight pitch bend: start 10 cents flat, rise to true pitch over 0.2s (dramatic entrance)
  - After stinger completes (0.8s), resume ambient music in new palette (crossfade already handled by D-02)
- Add `soundActTransition` to `SoundKind` enum
- Trigger from game.nim where `actTitle` state is entered

**Files:** `src/systems/audio.nim`, `src/game.nim`

**Testing:** Cross an act boundary. Verify: ambient fades, stinger plays in new act's key, ambient resumes. Stinger should feel like a narrative punctuation mark.

---

### D-10 · Footstep sounds `[low]`

**Depends on:** A-01 (CoreAudio — complete)

**Context:** Characters moving along the ground should produce subtle footstep sounds scaled by character weight/size.

**What to do:**
- While a character is grounded and moving horizontally (abs(vx) > 50 px/s):
  - Emit a footstep sound at regular intervals based on character speed:
    - Interval: `0.3 - 0.1 * (abs(vx) / maxSpeed)` seconds (faster movement = faster steps, range 0.2s-0.3s)
  - Track `footstepTimer: float` per character
- Sound parameters vary by character:
  - **Bruno:** deep tap — 120Hz, 15ms, amplitude 0.06. Heavy.
  - **Pip:** light patter — 400Hz, 10ms, amplitude 0.03. Tiny.
  - **Cara:** quick click — 350Hz, 8ms, amplitude 0.04. Nimble.
  - **Luca/Felix/Ivy:** medium tap — 200-280Hz, 12ms, amplitude 0.04.
- Very low amplitude — these should be felt more than heard. Subliminal rhythm.
- No footstep sounds while in the air, on moving platforms, or while idle
- Add `soundFootstep` to `SoundKind` with a character parameter for pitch/amplitude selection

**Files:** `src/systems/audio.nim`, `src/entities/character.nim` (add `footstepTimer: float` field), `src/game.nim` (emit footsteps in movement update)

**Testing:** Move Bruno — verify deep, slow footsteps. Move Pip — verify light, quick patter. Stand still — no footsteps. Jump — no footsteps in air.

---

### D-11 · Interactive element sounds `[medium]`

**Depends on:** A-01 (CoreAudio — complete)

**Context:** Buttons, switches, and exits need distinct activation sounds for clear gameplay feedback.

**What to do:**
- **Button/switch activation click:**
  - On button press (character steps on plate): short mechanical click — 800Hz spike (2ms) followed by 200Hz resonance (20ms). Amplitude 0.10. Satisfying.
  - On button release (character steps off): softer reverse click — 200Hz to 400Hz sweep (15ms). Amplitude 0.06.
  - Weight-sensitive buttons (Bruno-only): deeper variant — 400Hz spike, 100Hz resonance, 25ms. Heavier.
  - Add `soundButtonPress`, `soundButtonRelease` to `SoundKind`
- **Exit door activation chime:**
  - When a character reaches their exit zone: bright ascending two-note chime — character's note (from G-02 mapping if available, else 440Hz) followed by its fifth (×1.5), each 60ms, triangle wave. Amplitude 0.08.
  - Each character's exit chime is unique because the base note differs
  - Add `soundExitReached` to `SoundKind` (may already exist — extend with character-aware pitch)
- Wire sounds to button state changes in game.nim and exit detection in physics.nim

**Files:** `src/systems/audio.nim`, `src/game.nim`, `src/systems/physics.nim`

**Testing:** Step on a button — click. Step off — softer click. Bruno on weight button — deeper click. Character reaches exit — ascending chime.

---

### D-12 · Death dissolve tone `[medium]`

**Depends on:** A-01 (CoreAudio — complete)

**Context:** The current `soundDeath` may be harsh or punishing. Death should sound gentle — a soft dissolve that communicates "try again" not "you failed."

**What to do:**
- Replace or refine `soundDeath` with a gentle dissolve tone:
  - Descending pitch sweep: start at character's note frequency (or 350Hz default), sweep down to 60% of starting frequency over 200ms
  - Waveform: sine with slight detuning (two sines 3Hz apart for gentle beating)
  - Amplitude: 0.08 — soft, not startling
  - Envelope: 10ms attack, 200ms sustain with pitch sweep, 100ms decay tail
  - Add subtle filtered noise layer (very low amplitude, 0.02) during the sweep — sounds like dissolving
- The tone should pair emotionally with the death dissolve particle effect (C-07) — both communicate "dispersing" not "dying"
- No jarring sounds — this is a contemplative game about friendship

**Files:** `src/systems/audio.nim`

**Testing:** Die on a hazard. Sound should be gentle descending tone, not harsh or punishing. Should feel like "dissolving" not "crashing."

---

### D-13 · Checkpoint zones `[high]`

No dependencies.

**Context:** Currently, characters respawn at their initial `spawnX`/`spawnY` (set on level load) when they die. For longer levels in Acts 3-5, dying near the end forces the player to replay the entire level. Checkpoint zones are invisible mid-level respawn points that make failure less punishing and encourage experimentation.

**What to do:**
- Add `Checkpoint` type to `src/entities/level.nim`:
  ```
  Checkpoint* = object
    x*, y*: float        # top-left corner of the trigger zone
    width*, height*: float  # zone dimensions (invisible rect)
  ```
- Add `checkpoints*: seq[Checkpoint]` field to the `Level` type
- Add `activeCheckpointX*, activeCheckpointY*: float` fields to `Character` (initialized to `spawnX`/`spawnY` on level load)
- **Activation detection:** In the physics update loop, for each character, check AABB overlap with each checkpoint zone (use bumpy). On first overlap:
  - Set `char.activeCheckpointX = checkpoint.x + checkpoint.width / 2`
  - Set `char.activeCheckpointY = checkpoint.y` (top of zone — spawn at platform level)
  - Mark checkpoint as activated for this character (track `activatedCheckpoints: set[int]` per character, indexed by checkpoint order)
- **Respawn at checkpoint:** On death, set `char.spawnX = char.activeCheckpointX`, `char.spawnY = char.activeCheckpointY` before triggering respawn. The existing death/respawn animation (C-07) plays at the checkpoint location instead of level start.
- **Checkpoints are per-character:** Each character tracks their own last activated checkpoint independently. Characters in different parts of the level respawn at their respective checkpoints.
- **Visual feedback on first activation:** Subtle pulse of warm light (character-colored, 0.3s fade, one-shot). Use a single-frame glow burst: emit 6 particles in character color from checkpoint center, low velocity (30 px/s), upward drift, 0.4s life. Create `emitCheckpointActivation(x, y, color)` in particles.nim.
- **Checkpoint placement:** Acts 1-2 levels are short and don't need checkpoints. Add 1-3 checkpoints to Act 3-5 levels, placed after major puzzle sections (after a button+door sequence, after a difficult jump chain, etc.). Level designers specify checkpoint zones in level definitions.
- **No visual representation at rest:** Checkpoints are invisible during normal play. Only the activation flash reveals them. Players discover checkpoints by walking through them.

**Files:** `src/entities/level.nim` (new type + field), `src/entities/character.nim` (new fields), `src/systems/physics.nim` (activation detection, respawn override), `src/systems/particles.nim` (activation effect), `src/systems/levels.nim` (place checkpoints in Act 3-5 levels), `src/game.nim` (initialize checkpoint fields on level load)

**Testing:** Place a checkpoint in a test level. Die after crossing it — respawn at checkpoint, not level start. Die before crossing it — respawn at level start. Two characters cross different checkpoints — each respawns at their own. Verify activation particle flash on first crossing.

---

### D-14 · Bounce pads `[medium]`

No dependencies.

**Context:** Bounce pads are fun, playful platform elements that launch characters upward. They add variety to level design without requiring character stacking for vertical reach.

**What to do:**
- Add `BouncePad` type to `src/entities/level.nim`:
  ```
  BouncePad* = object
    x*, y*: float           # position (top-left)
    width*: float           # pad width (default 60)
    height*: float          # pad height (default 10, thin strip)
    launchVelocity*: float  # upward launch speed (default -600 px/s)
  ```
- Add `bouncePads*: seq[BouncePad]` field to the `Level` type
- **Physics:** In the collision pass, treat bounce pads as platforms (characters land on them). On landing contact from above (character's bottom touches pad's top):
  - Override character's vy with `bouncePad.launchVelocity` (ignoring current velocity)
  - Character cannot hold-cancel a bounce — full launch always applies
  - Trigger squash-stretch: wide squash (squashX=1.3, squashY=0.8) then tall stretch (squashX=0.8, squashY=1.25) via tween
- **Visual rendering:** Colored platform strip with animated upward chevrons:
  - Pad rendered as a filled rectangle in a bright accent color (per-act themed or level-specified)
  - 2-3 small chevron arrows (^) drawn above the pad surface, animating upward on a 0.5s sine cycle (gentle bounce on chevron Y offset, 3-5px amplitude)
  - Chevrons in a brighter tint of the pad color, low alpha (0.4)
- **Particles:** On bounce, emit 6-8 particles in pad color fanning outward from the pad surface:
  - Fan angle 120 degrees, velocity 60-120 px/s, life 0.3s
  - Create `emitBouncePadLaunch(x, y, width, color)` in particles.nim
- **Audio:** Springy bounce sound (procedural):
  - Quick pitch-up sweep 200-500Hz, 60ms, amplitude 0.08
  - Add `soundBouncePad` to `SoundKind`
- **Level placement:** Introduce bounce pads in Act 3+ levels. Good for: reaching high platforms without stacking, launching characters across gaps, creating fun movement sequences.

**Files:** `src/entities/level.nim` (new type + field), `src/systems/physics.nim` (collision + launch), `src/systems/renderer.nim` (pad rendering + chevrons), `src/systems/particles.nim` (launch particles), `src/systems/audio.nim` (bounce sound), `src/systems/levels.nim` (place pads in Act 3+ levels)

**Testing:** Step onto a bounce pad — character launches upward with correct velocity. Verify: squash-stretch animation, particles, sound. Cannot cancel the bounce mid-air (only normal abilities like double-jump apply after launch). Different pad configurations launch at different velocities.

---

## Dependency Graph

```
A-01 (CoreAudio) ✓ ──┬── D-01 (UI sounds) ✓
                      ├── D-02 (Tonal palettes) ✓
                      ├── D-05 (Per-character jump sounds)
                      ├── D-06 (Velocity-scaled landing sounds)
                      ├── D-10 (Footstep sounds)
                      ├── D-11 (Interactive element sounds)
                      └── D-12 (Death dissolve tone)

D-01 (UI sounds) ✓ ── D-07 (Musical menu hover notes)

D-02 (Tonal palettes) ✓ ──┬── D-08 (Level complete fanfare)
                           └── D-09 (Act transition stinger)

D-03 (Control curves) — no deps
D-04 (Moving platforms) ~ — mostly complete
D-13 (Checkpoint zones) — no deps
D-14 (Bounce pads) — no deps
```

**Remaining work:** D-03 (control curve tuning), D-04 (verification/polish), D-05 (per-character jump sounds), D-06 (velocity-scaled landing sounds), D-07 (musical menu hover notes), D-08 (level complete fanfare), D-09 (act transition stinger), D-10 (footstep sounds), D-11 (interactive element sounds), D-12 (death dissolve tone), D-13 (checkpoint zones), D-14 (bounce pads).

## Cross-Area Dependencies

- **D-01** (complete) enhances **B-02** (menu), **B-05** (pause, complete), **B-06** (transitions, complete), **B-08** (level select) with audio feedback.
- **D-02** (complete) pairs with **C-10** (ambient lighting, complete) — both create per-act atmosphere.
- **D-04** (moving platforms, mostly complete) introduces an entity type used by **H-06** (Acts 3-5 difficulty design) level definitions. Moving platforms appear in campaign levels.
- **D-04** is a dependency for **H-06** — levels that use moving platforms depend on correct platform physics.
- **D-05** (per-character jump sounds) pairs with **C-03** (jump particles, complete) and **C-12** (Pip double-jump ring) — visual and audio feedback fire together on jump.
- **D-06** (velocity-scaled landing sounds) pairs with **C-11** (universal landing dust), **B-09b** (landing squash), and **C-08b** (landing shake) — all four fire on the same landing event for maximum impact feel.
- **D-07** (musical menu hover notes) extends **D-01** and enhances **B-02** (main menu) and **B-05c** (pause buttons, complete).
- **D-08** (level complete fanfare) replaces the fixed arpeggio and should trigger alongside **F-04a** (slow-motion beat) and **F-04c** (confetti).
- **D-09** (act transition stinger) triggers during **B-06c** (act title cards, complete).
- **D-11** (interactive element sounds) complements **C-05** (button shimmer, complete) and **C-14** (button visual depress) — audio + visual on same event.
- **D-12** (death dissolve tone) pairs with **C-07** (death dissolve, complete) and **B-06d** (death flash, complete).
- **D-13** (checkpoint zones) reduces death penalty — pairs with **C-07** (death dissolve, complete) for respawn animation at checkpoint location. Checkpoint placement in levels coordinates with **H-06** (difficulty design).
- **D-14** (bounce pads) adds a new level element type used by **H-06** (difficulty design) in Act 3+ levels. Bounce squash-stretch uses the same fields as **B-09a** (squash-stretch, complete). Bounce sound extends `SoundKind` alongside **D-05** and **D-11**.
- **G-02** (harmonic proximity audio) can share character note mappings with **D-05** (per-character jump sounds) and **D-11** (exit chimes) — all reference the same per-character frequency assignments.

## Technical Notes

- The audio system's `SoundKind` enum is the extension point for new sounds. Each kind maps to a synthesis case in the callback.
- Control curves (D-03): use `moveToward` helper. This is cleaner than friction multipliers.
- Moving platforms (D-04): the "riding" mechanic must apply platform velocity *after* collision resolution, not before.
- Per AGENTS.md, use bumpy's `Rect` type for platform AABBs and vmath's `Vec2` for waypoints.
- All new sounds use procedural synthesis — no audio file assets needed. Keep the existing synthesis approach (direct PCM generation in the AudioQueue callback).
- 16-voice mixer has limited slots. Footsteps (D-10) at high frequency could consume voices. Solution: footsteps share a single voice slot per character (overwrite, don't queue). Only the active character's footsteps play.
- Velocity capture for D-06: landing velocity must be captured *before* the collision response zeros vy. Store `preCollisionVY` on the frame of landing.
- Per-character frequency constants (D-05, D-06, D-11): define in `src/constants.nim` alongside character colors and dimensions. Keep character identity data colocated.
- Musical menu hover notes (D-07): the button index maps to a note. If menu structure changes (B-02 adds/removes buttons), the note mapping stays indexed 0-N.
- Death dissolve tone (D-12): the detuned-sine beating effect (3Hz) creates a gentle warble. Two oscillators at `freq` and `freq + 3.0` summed and halved.
- Checkpoint zones (D-13): checkpoints are invisible AABB zones. Use bumpy `overlaps()` for detection. Per-character tracking means 6 independent spawn point overrides — no shared state. The `spawnX`/`spawnY` fields already exist on Character; `activeCheckpointX`/`activeCheckpointY` are new fields that override them on death.
- Bounce pads (D-14): treat as a special platform subtype. Collision resolution is identical to platforms (character lands on top), but the response overrides vy instead of zeroing it. Bounce pads don't move — they're static. The `launchVelocity` field allows per-pad tuning (gentle bounces at -400 px/s, big launches at -800 px/s).
