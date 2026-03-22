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

### F-04 · Happy bounce on level complete `[medium]`

No dependencies.

**What to do:**
- When all characters reach their exits (level win condition met), before the level-complete transition fires:
  - Each character at their exit performs a happy bounce: `squashY = 0.8` (compressed) then release to overshoot (`squashY = 1.15`) and settle back to 1.0 over 0.4s
  - Stagger bounces with 100ms delay per character (by character index)
  - Change mouth to a happy arc (upward curve) during bounce sequence (F-01 faces are implemented — mouth already widens when celebrating)
- The level win flow in `src/game.nim` has a `levelWinTimer` — the happy bounce fires during this window before fade-out
- Add `celebrateBounce: bool` and `celebrateTimer: float` to character state

**Files:** `src/game.nim`, `src/entities/character.nim`, `src/systems/renderer.nim`

**Testing:** Complete a level with multiple characters. Verify staggered happy bounces before transition. Verify mouth changes to celebratory expression.

---

## Dependency Graph

```
F-01 (Faces) ✓ ── F-03 (Proximity awareness) ~

F-02 (Idle fidgets) — no deps
F-04 (Happy bounce) — no deps
```

F-01 is complete. F-03 is partially complete. F-02 and F-04 can start in parallel.

## Cross-Area Dependencies

- **F-01** (faces, complete) enables **F-02** (Cara's look-around, Felix's blink) and **F-03** (proximity eye tracking) at full richness.
- **F-03** (proximity awareness) complements **G-01** (proximity glow blending) — both react to character distance.
- **F-04** (happy bounce) fires during the level win window. Should cooperate with **B-06** (level transition, complete) — bounce completes before fade-out begins.

## Technical Notes

- Characters use `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` for rendering. Face features use these derived values, not raw position/size.
- Faces render on top of character body but under the glow — naturally embedded.
- Idle fidgets (F-02) must reset immediately when input arrives. `idleTimer` resets to 0 on movement. Fidgets should decay smoothly.
- Chroma's `lighten()` / `darken()` for color brightness effects.
- The mouth already widens during celebration (renderer has celebration-aware mouth rendering) — F-04 leverages this.
