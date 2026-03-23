# Area F — Emotional Expression & Cuteness

**Goal:** Characters feel alive and adorable. Personality through animation.

**Priority:** High — F-01 (faces), F-02 (idle fidgets), and F-03 (proximity awareness) are all complete. Remaining work is F-04 refinements (slow-motion beat, happy eye arcs, confetti detail).

---

## Current State

**Character rendering:** `src/systems/renderer.nim` (897 lines) renders each character as a filled colored rectangle with:
- **Faces:** Eyes (white sclera + dark pupils) with directional tracking — pupils follow proximity target, look direction, or facing. Blink state hides eyes during blinks. Mouth rendered in character color darkened via Chroma, wider when celebrating.
- **Squash/stretch deformation:** `drawX`, `drawY`, `drawWidth`, `drawHeight` incorporate deformation.
- **3-pass additive glow halo** with dynamic scale and color warming.
- **Proximity effects:** Characters lean toward each other (<80px), colors brighten, connection lines drawn between nearby characters.
- **Death flash:** Red flash 3 times then hide. Respawn fade-in via `respawnAlpha()`.
- **Active character** white border, previous character dim overlay.

**Animation:** `src/entities/character.nim` (268 lines) has:
- `idleSway()` — sine-based height oscillation when idle >0.5s
- `updateAnimation()` — squash recovery, idle timer, landing timer, contentment tracking
- `idleFidgetTimer: float` — staggered per-character, initialized to `colorIndex * 0.5`
- Per-character idle fidgets triggered after 2s grounded idle:
  - Pip: small bounce (squashY=0.9 every 3s)
  - Luca: dreamy side-sway (sinusoidal idleOffsetX at 1.5 rad/s)
  - Bruno: weight shift (squashX oscillates ±0.03 on 4s sine)
  - Cara: look-direction cycling (-1, +1, 0 every 1s)
  - Felix: slow blink (eyes close 0.2s every 5s)
  - Ivy: gentle breathing (squashY ±0.02 on 3s sine)
- `facingRight: bool`, `idleTimer: float`, `contentment: float`, `proximityLean: float`, `proximityTarget: int`, `pupilOffset: float`, `isolationTimer: float` fields

**Tween system:** `src/systems/animation.nim` (116 lines) — `TweenPool` with 64 slots, 6 easing functions, delayed start, completion callbacks.

**Particle system:** `src/systems/particles.nim` (328 lines) — 14 emission types including `emitCompletion()` (8 particles per character on level win).

**Level celebration in game:** `src/game.nim` (1,012 lines) — on all characters reaching exits: `celebrating=true` with staggered `celebrateTimer`, `emitCompletion()` per character, `triggerFlash(white, 0.5)`, `soundLevelComplete` ascending arpeggio, camera `accentLevelComplete()`. Mouth widens during celebration. Stars awarded (time/deaths/secret).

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

### F-02 · Idle personality animations `[high]` — COMPLETE

All 6 per-character idle fidgets implemented in `src/entities/character.nim`, triggered when `idleTimer > 2.0`:
- **Pip (doubleJump):** small bounce — squashY=0.9, recovers over 0.3s, every 3s
- **Luca (floatAbility):** dreamy side-sway — sinusoidal `idleOffsetX` at 1.5 rad/s
- **Bruno (heavy):** weight shift — squashX oscillates ±0.03 on sin(idleTimer * PI/2), 4s period
- **Cara (wallJump):** look-around — look direction cycles -1 → +1 → 0 every 1s
- **Felix (coyoteTime):** slow blink — eyes close for 0.2s every 5s
- **Ivy (gracefulFall):** gentle breathing — squashY = 1.0 ± 0.02 on 3s sine period

Staggered start via `idleFidgetTimer = float(colorIndex) * 0.5`. Fidgets reset immediately when movement input arrives.

**Files:** `src/entities/character.nim`, `src/systems/renderer.nim`

---

### F-03 · Proximity awareness reactions `[medium]` — COMPLETE

**Depended on:** F-01

Fully implemented across renderer and game loop:
- **Lean:** Characters lean 0-2px toward nearest character within 80px. `proximityLean` field with smooth interpolation (3.0 * dt).
- **Eye tracking:** Pupils track proximity target — `pupilOffset` thresholded to -1/0/+1 pixel, smooth update (10.0 * dt).
- **Color brighten:** `brightenAmt = 0.05 * (1.0 - min(1.0, dist / 80.0))` via Chroma lighten.
- **Multi-character:** Faces the closest character when multiple are nearby.
- **Smooth revert:** All values lerp back when characters separate.
- **Contentment:** `contentment` float (0-1) increases when near others, affects glow warmth.
- **Isolation tracking:** `isolationTimer` counts seconds without any neighbor within 200px.
- **Connection lines:** Drawn between nearby characters in renderer.

**Files:** `src/entities/character.nim`, `src/systems/renderer.nim`, `src/game.nim`

---

### F-04a · Level complete slow-motion beat `[high]`

No dependencies.

**What to do:**
- When all characters reach their exits, trigger a brief slow-motion beat before the celebration plays
- Introduce `dynamicTimeScale: float` in game state (does not exist yet — game uses fixed `FIXED_TIMESTEP`). Multiply dt by `dynamicTimeScale` in the game loop update.
- On level win trigger: set `dynamicTimeScale = 0.5` for 0.4s (brief slow-motion feel), then restore to 1.0 for the celebration sequence
- Total celebration duration ~1.0s from trigger before handing off to level transition (B-06b)
- `dynamicTimeScale` is distinct from the global time scale constant — it's a runtime multiplier

**Files:** `src/game.nim`

**Testing:** Complete a level — verify brief slow-motion pause before celebration bounces begin.

---

### F-04b · Character happy bounce on level complete `[high]` — MOSTLY COMPLETE

**Depends on:** F-04a

**What exists:**
- `celebrating: bool` and `celebrateTimer: float` fields on Character
- Staggered activation: `celebrateTimer = float(i) * 0.1 + 0.001` per character
- Celebration bounce: squashY compresses to 0.8, bounces to 1.15, recovers via 8.0 * dt damping
- `emitCompletion()` particle burst (8 particles per character) at center
- `soundLevelComplete`: ascending arpeggio (300→400→500→600 Hz, 100ms per step)
- `triggerFlash(white, 0.5)` screen flash
- Camera `accentLevelComplete()`: boost + upward impulse + 0.18s hold
- Mouth widens during celebration

**What's missing:**
- **Happy eye arcs:** Spec says eyes should become happy upward arcs during celebration (replacing dot pupils with curved lines). Currently eyes remain as dots. Requires a `celebratingEyes: bool` state that the renderer checks to draw arcs instead of circles.
- **Per-character bounce sound:** Spec says each character's bounce triggers a tiny click at their note pitch (from G-02 mapping). Currently only the global level complete chime plays. This is complementary to G-02 (harmonic proximity audio) — doesn't block, but enhances.

**Files:** `src/systems/renderer.nim` (happy eye arcs), `src/game.nim`, `src/entities/character.nim`

**Testing:** Complete a level with multiple characters. Verify staggered bounces, happy eye arcs during celebration, particle bursts, ascending chime.

---

### F-04c · Level complete confetti particles `[medium]`

**Depends on:** F-04a

**What exists:** `emitCompletion()` emits 8 standard particles per character at their center position.

**What to enhance:**
- Increase to 8-10 particles per character emitted at bounce apex (not center position)
- Particles should be tiny rectangles that tumble (rotate while falling) — add rotation to particle rendering
- Character-colored with white tint, 0.8s life, gravity-affected
- Combined across all characters (6 × 8-10 = 48-60 particles) creates a multi-colored celebration burst
- Confetti particles should continue rendering during the fade-out transition for visual continuity

**Files:** `src/systems/particles.nim`

**Testing:** Complete a level. Verify confetti emits at bounce apex, tumbles while falling, multi-colored.

---

## Dependency Graph

```
F-01 (Faces) ✓ ── F-03 (Proximity awareness) ✓

F-02 (Idle fidgets) ✓ — no deps

F-04a (Slow-motion beat) ──┬── F-04b (Happy bounce) ~
                           └── F-04c (Confetti particles)
```

**Remaining work:** F-04a (slow-motion beat — needs `dynamicTimeScale`), F-04b (happy eye arcs), F-04c (confetti detail enhancement).

## Cross-Area Dependencies

- **F-01** (faces, complete) enabled **F-02** (Cara's look-around, Felix's blink) and **F-03** (proximity eye tracking) at full richness.
- **F-02** (idle fidgets, complete) used by **B-10a** (win celebration) — characters do idle fidgets at 1.5x speed on the win screen.
- **F-03** (proximity awareness, complete) complements **G-01** (proximity glow blending) — both react to character distance. They share proximity calculations computed once per frame in game.nim.
- **F-04** (level celebration) fires during the level win window. Cooperates with **B-06b** (level transition, complete) — bounce completes before fade-out begins. Per-character bounce notes complement **G-02** (harmonic proximity audio).

## Technical Notes

- Characters use `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` for rendering. Face features use these derived values, not raw position/size.
- Faces render on top of character body but under the glow — naturally embedded.
- Idle fidgets (F-02, complete) reset immediately when input arrives. `idleTimer` resets to 0 on movement.
- Chroma's `lighten()` / `darken()` for color brightness effects.
- Happy eye arcs (F-04b): draw as small arc paths via Pixie or approximate with a thin upward-curving rect. Check `celebrating` bool in the eye-rendering section of renderer.nim.
- Slow-motion for F-04a: introduce `dynamicTimeScale: float` in game state, multiply dt by it. Set to 0.5 for 0.4s on level win trigger, then restore to 1.0. Distinct from the global time scale constant.
- Confetti tumble (F-04c): add `angle: float` and `angularVelocity: float` to particle type. Rotate the particle rect by `angle` during rendering.
