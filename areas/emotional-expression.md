# Area F — Emotional Expression & Cuteness

**Goal:** Characters feel alive and adorable. Personality through animation.

**Priority:** High — F-01 (faces) is complete. F-02 (idle fidgets) and F-03 (proximity awareness) add the personality layer.

---

## Current State

**Character rendering:** `src/systems/renderer.nim` (601 lines) renders each character as a filled colored rectangle with:
- **Faces:** Eyes (white sclera + dark pupils) with directional tracking — pupils follow proximity target, look direction, or facing. Blink state hides eyes during blinks. Mouth rendered in character color darkened via Chroma, wider when celebrating.
- **Squash/stretch deformation:** `drawX`, `drawY`, `drawWidth`, `drawHeight` incorporate deformation.
- **3-pass additive glow halo** with dynamic scale and color warming.
- **Proximity effects:** Characters lean toward each other (<80px), colors brighten, connection lines drawn between nearby characters.
- **Death flash:** Red flash 3 times then hide. Respawn fade-in via `respawnAlpha()`.
- **Active character** white border, previous character dim overlay.

**Animation:** `src/entities/character.nim` (185 lines) has `idleSway()` which applies sine-based height oscillation when idle >0.5s. `updateAnimation()` handles squash recovery, idle timer, landing timer, contentment tracking. `facingRight: bool`, `idleTimer: float`, `contentment: float` fields exist.

**Tween system:** `src/systems/animation.nim` (117 lines) — `TweenPool` with 64 slots, 5 easing functions, delayed start, completion callbacks.

**Particle system:** `src/systems/particles.nim` (289 lines) — 14 emission types. No character-emotion-driven particles.

---

## Tickets

### F-01 · Character faces `[high]` — COMPLETE

Character faces are fully implemented in `src/systems/renderer.nim`:
- Eyes: white sclera + dark pupils, size proportional to character width
- Pupils track: proximity target (nearest character), look direction, or facing direction
- Blink state: eyes hidden during blinks
- Mouth: horizontal line in darkened character color (Chroma), wider when celebrating
- Features respect squash/stretch deformation via `drawX/Y/Width/Height`
- Size scaling per character (Bruno has larger features, Pip has tiny features)

**Files:** `src/systems/renderer.nim`

---

### F-02 · Idle personality animations `[high]`

No dependencies.

**What to do:**
- When a character has been idle for >2.0s (`idleTimer > 2.0`), play a personality-specific fidget animation. Each character gets a unique idle behavior looping on a staggered timer.
- **Pip (doubleJump):** small bounce in place — brief upward squash impulse (`squashY = 0.9`, recover over 0.3s) every 3s.
- **Luca (floatAbility):** dreamy side-to-side sway — sinusoidal horizontal offset `2px * sin(time * 1.5)`, slower and wider than default idle sway.
- **Bruno (heavy):** weight shift — slight horizontal squash alternation: `squashX` oscillates between 0.97 and 1.03 over a 4s period.
- **Cara (wallJump):** look around — eyes shift left for 1s, then right for 1s, then center. If F-01 isn't done yet, approximate with horizontal jitter. (F-01 is done, so use eye direction.)
- **Felix (coyoteTime):** slow blink — eyes close briefly (render at 0 height for 0.2s) every 5s. Patient, unhurried.
- **Ivy (gracefulFall):** gentle breathing — height oscillation +-1px at a slow period (3s). Specific to Ivy's rhythm.
- Add `idleFidgetTimer: float` field to `Character` and per-ability fidget period constant
- Stagger start times: `idleFidgetTimer` initializes to `character.id * 0.5`

**Files:** `src/entities/character.nim` (new field + fidget logic in `updateAnimation()`), `src/systems/renderer.nim` (eye blink for Felix, eye shift for Cara)

**Testing:** Let all characters sit idle for 5+ seconds. Each should exhibit their unique fidget. Fidgets should not interfere with normal movement when input resumes.

---

### F-03 · Proximity awareness reactions `[medium]` — PARTIALLY COMPLETE

**Depends on:** F-01 (complete)

**What exists:** The renderer already implements proximity effects: characters lean toward each other when within ~80px, colors brighten, connection lines are drawn between nearby characters, and pupils track the nearest character.

**What may remain (verify against spec):**
- Lean: 1-2px toward nearest character, linear interpolation based on distance (closer = more lean, max 2px at 20px, 0px at 80px+)
- Eye direction: pupils look toward nearest character (override facing-direction shift)
- Color brighten: Chroma increase lightness by `5% * (1.0 - distance/80.0)`
- Multi-character: face the closest one when multiple are nearby
- Smooth revert over 0.3s when separating (lerp lean, pupils, brightness back to normal)
- `proximityLean: float` and `proximityTarget: int` fields on Character for smooth interpolation

**Files:** `src/entities/character.nim`, `src/systems/renderer.nim`, `src/game.nim`

**Testing:** Move two characters close together, verify lean and eye tracking. Separate them, verify smooth revert. Test with 3+ characters.

---

### F-04 · Level complete celebration moment `[high]` — MOSTLY COMPLETE

No dependencies.

When all characters reach their exits, the game pauses for a brief celebratory beat before the level transition fires. This moment is the player's reward.

**What exists:**
- `celebrating: bool` and `celebrateTimer: float` fields on Character
- Staggered activation: `celebrateTimer = float(i) * 0.1 + 0.001` per character
- Celebration bounce: squashY compresses to 0.8, bounces to 1.15, recovers via 8.0 * dt damping
- `emitCompletion()` particle burst (8 particles per character) at each character's center
- `soundLevelComplete`: ascending arpeggio (300→400→500→600 Hz, 100ms per step)
- `triggerFlash(white, 0.5)` screen flash
- Camera `accentLevelComplete()`: boost + upward impulse + 0.18s hold
- Mouth widens during celebration (renderer is celebration-aware)
- Stars awarded based on time/deaths/secret

**What's missing vs spec vision:**
- **Slow-motion beat:** Spec calls for game time slowing to 50% for 0.4s (brief slow-motion) before celebration plays at normal speed. Currently no dynamic time scale change — game uses fixed TIME_SCALE=0.83 globally.
- **Sound per bounce:** Spec says each character's bounce triggers a tiny click at their note pitch (G-02 mapping). Currently only the global level complete chime plays. Requires G-02 (harmonic proximity audio) for per-character notes — complementary, not blocking.
- **Particle confetti detail:** Spec says confetti particles should be tiny rectangles that tumble (rotate while falling), character-colored with white tint, 0.8s life, gravity-affected. Current `emitCompletion()` emits 8 standard particles. Could be enhanced with more particles and tumble rotation.
- **Happy eye arcs:** Spec says eyes become happy upward arcs and mouths curve into smiles. Mouth widening exists. Eye arcs (replacing dot pupils with curved lines) not yet implemented.

**Files:** `src/game.nim`, `src/entities/character.nim`, `src/systems/renderer.nim`, `src/systems/particles.nim`, `src/systems/audio.nim`

**Testing:** Complete a level with multiple characters. Verify staggered happy bounces, particle bursts, ascending chime, white flash, camera accent. Check for slow-motion gap if implemented.

---

## Dependency Graph

```
F-01 (Faces) ✓ ── F-03 (Proximity awareness) ~

F-02 (Idle fidgets) — no deps
F-04 (Level celebration) ~ — mostly complete
```

F-01 is complete. F-03 is partially complete. F-04 is mostly complete (missing slow-motion, per-character notes, happy eye arcs). F-02 can start independently.

## Cross-Area Dependencies

- **F-01** (faces, complete) enables **F-02** (Cara's look-around, Felix's blink) and **F-03** (proximity eye tracking) at full richness.
- **F-03** (proximity awareness) complements **G-01** (proximity glow blending) — both react to character distance.
- **F-04** (level celebration) fires during the level win window. Should cooperate with **B-06** (level transition, complete) — bounce completes before fade-out begins. Per-character bounce notes complement **G-02** (harmonic proximity audio). Slow-motion requires dynamic time scale in game loop.

## Technical Notes

- Characters use `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` for rendering. Face features use these derived values, not raw position/size.
- Faces render on top of character body but under the glow — naturally embedded.
- Idle fidgets (F-02) must reset immediately when input arrives. `idleTimer` resets to 0 on movement. Fidgets should decay smoothly.
- Chroma's `lighten()` / `darken()` for color brightness effects.
- The mouth already widens during celebration (renderer has celebration-aware mouth rendering). Happy eye arcs (curved line replacing dot pupils during celebration) are the remaining face expression for F-04.
- Slow-motion for F-04: introduce `dynamicTimeScale: float` in game state, multiply dt by it. Set to 0.5 for 0.4s on level win trigger, then restore to 1.0. Distinct from the global `TIME_SCALE` constant.
