# Area F — Emotional Expression & Cuteness

**Goal:** Characters feel alive and adorable. Personality through animation.

**Priority:** High — small visual details that transform rectangles into characters players care about. F-01 (faces) is especially high-impact for minimal effort.

---

## Current State

**Character rendering:** `src/systems/renderer.nim` (408 lines) renders each character as a filled colored rectangle with squash/stretch deformation, a 3-pass additive glow halo (pulsing intensity), death flash sequence, respawn fade-in, and contentment glow when at exit. Characters are solid colored rectangles — no faces, no eyes, no mouth.

**Animation:** `src/entities/character.nim` (185 lines) has `idleSway()` which applies a gentle sine-based height oscillation when the character has been idle for >0.5s. The `updateAnimation()` proc handles squash recovery (lerp back to 1.0), idle timer tracking, landing timer decay, and contentment tracking. There are no per-character personality fidgets — all characters idle the same way.

**Tween system:** `src/systems/animation.nim` (117 lines) provides a `TweenPool` with 64 slots, easing functions (linear, easeInOutCubic, easeOutCubic, easeIn, easeOutElastic, easeOutBounce), delayed start, and completion callbacks. Available for driving animation sequences.

**Particle system:** `src/systems/particles.nim` (290 lines) handles various particle effects. No character-emotion-driven particles exist.

**Character data:** Each character has `facingRight: bool` (set by movement direction), `idleTimer: float` (time since last movement), `contentment: float` (proximity-to-exit warmth).

---

## Tickets

### F-01 · Character faces `[high]`

**What to do:**
- Add tiny dot eyes and a subtle mouth to each character rectangle, rendered in the character rendering pass in `src/systems/renderer.nim`
- **Eyes:** 2 small filled circles positioned in the upper third of the character rect
  - Eye radius proportional to character size: `max(2, character.width / 12)` pixels
  - Horizontal spacing: eyes centered horizontally, separated by `character.width * 0.3`
  - Vertical position: `character.y + character.height * 0.25` (upper quarter)
  - Color: white fill with a tiny dark pupil (1px smaller radius, offset slightly in facing direction)
  - When `facingRight`: pupils shift 1px right. When facing left: shift 1px left.
- **Mouth:** thin horizontal line or shallow arc in the lower third
  - Position: `character.y + character.height * 0.7`
  - Width: `character.width * 0.25`
  - Default expression: neutral (straight line, 1px height)
  - Color: slightly darker shade of the character's color (use Chroma `darken()` by 30%)
- Size scaling per character:
  - Bruno (40×40): slightly larger eyes (radius 3-4px), wider mouth — gentle giant expression
  - Pip (24×24): small eyes (radius 2px), tiny mouth — cute and curious
  - Cara (20×20): smallest, very compact features
  - Felix (20×50): eyes in upper portion of tall rect, looks distinctive
- Render eyes and mouth using `drawFilledRect()` calls in `render_backend.nim` (approximate circles with small filled rects, or use Pixie to draw actual circles if performance allows)
- Eyes and mouth should respect squash/stretch deformation (`drawX`, `drawY`, `drawWidth`, `drawHeight`)

**Files:** `src/systems/renderer.nim`

**Testing:** Visual — all 6 characters have visible eyes and mouth. Eyes shift with facing direction. Features scale proportionally to character size.

---

### F-02 · Idle personality animations `[high]`

No dependencies.

**What to do:**
- When a character has been idle for >2.0s (`idleTimer > 2.0`), play a personality-specific fidget animation. Each character gets a unique idle behavior that loops on a staggered timer.
- **Pip (doubleJump):** small bounce in place — apply a brief upward squash impulse (`squashY = 0.9`, recover over 0.3s) every 3s. Not a real jump — purely visual.
- **Luca (floatAbility):** dreamy side-to-side sway — sinusoidal horizontal offset `2px * sin(time * 1.5)`, slower and wider than the default idle sway. Gentle, floaty feel.
- **Bruno (heavy):** weight shift — lean left then right. Apply slight horizontal squash alternation: `squashX` oscillates between 0.97 and 1.03 over a 4s period. Subtle, ponderous.
- **Cara (wallJump):** look around — eyes (from F-01) shift left for 1s, then right for 1s, then center. If F-01 isn't done yet, approximate with a slight horizontal position jitter (±1px).
- **Felix (coyoteTime):** slow blink — eyes close briefly (render eyes at 0 height for 0.2s) every 5s. Patient, unhurried. If F-01 isn't done, skip this fidget.
- **Ivy (gracefulFall):** gentle breathing — height oscillation ±1px at a slow period (3s). This extends the existing `idleSway()` but is specific to Ivy's rhythm.
- Add an `idleFidgetTimer: float` field to `Character` and a per-ability fidget period constant
- Stagger start times per character: `idleFidgetTimer` initializes to `character.id * 0.5` so they don't all fidget simultaneously

**Files:** `src/entities/character.nim` (new field + fidget logic in `updateAnimation()`), `src/systems/renderer.nim` (eye blink rendering for Felix/Cara look-around)

**Testing:** Let all characters sit idle for 5+ seconds. Each should exhibit their unique fidget. Fidgets should not interfere with normal movement when input resumes.

---

### F-03 · Proximity awareness reactions `[medium]`

**Depends on:** F-01 (needs eyes to look toward nearby characters)

**What to do:**
- Characters within 80px of another character react visually:
  - **Lean:** shift position 1-2px toward the nearest character. Use linear interpolation based on distance (closer = more lean, max 2px at 20px distance, 0px at 80px+).
  - **Eye direction:** pupils look toward the nearest character (override the default facing-direction pupil shift from F-01). Calculate angle from character center to nearest character center, shift pupils accordingly.
  - **Color brighten:** use Chroma to increase lightness by `5% * (1.0 - distance/80.0)` — brighter when closer.
- When multiple characters are nearby, face the closest one.
- When characters separate (>80px), revert smoothly over 0.3s (lerp lean back to 0, pupils back to facing direction, brightness back to normal).
- Add `proximityLean: float` and `proximityTarget: int` fields to `Character` for smooth interpolation state.
- Calculate nearest character distance in the game update loop (not in physics — this is purely visual).

**Files:** `src/entities/character.nim` (new fields), `src/systems/renderer.nim` (apply lean and eye direction), `src/game.nim` (proximity calculation in update loop)

**Testing:** Move two characters close together, verify lean and eye tracking. Separate them, verify smooth revert. Test with 3+ characters in proximity — should face closest.

---

### F-04 · Happy bounce on level complete `[medium]`

No dependencies (uses existing squash/stretch, not tweens).

**What to do:**
- When all characters have reached their exits (level win condition met), before the level-complete transition fires:
  - Each character at their exit performs a happy bounce: apply `squashY = 0.8` (compressed) then release to overshoot (`squashY = 1.15`) and settle back to 1.0 over 0.4s
  - Stagger bounces with 100ms delay per character (by character index)
  - If F-01 (faces) is implemented: change mouth to a happy arc (upward curve) during the bounce sequence
- The existing level win flow in `src/game.nim` has a `levelWinTimer` that counts up before transitioning. The happy bounce should fire during this timer window (there's time before the fade-out begins).
- Add a `celebrateBounce: bool` and `celebrateTimer: float` to character state, triggered when the win condition is first detected.

**Files:** `src/game.nim` (trigger celebration on win), `src/entities/character.nim` (celebration state + bounce logic), `src/systems/renderer.nim` (happy mouth if F-01 exists)

**Testing:** Complete a level with multiple characters. Verify staggered happy bounces before the transition. Verify mouth changes to happy arc if faces are implemented.

---

## Dependency Graph

```
F-01 (Faces) ── F-03 (Proximity awareness)

F-02 (Idle fidgets) — no deps
F-04 (Happy bounce)  — no deps
```

F-01, F-02, and F-04 can all start in parallel. F-03 needs F-01's eye rendering to be meaningful.

## Cross-Area Dependencies

- **F-01** (faces) is purely visual and has no upstream dependencies. It makes **F-02** (Cara's look-around, Felix's blink) and **F-03** (proximity eye tracking) richer but they can degrade gracefully without it.
- **F-03** (proximity awareness) complements **G-01** (proximity glow blending) — both react to character distance but one is visual expression, the other is lighting.
- **F-04** (happy bounce) fires during the level win window managed by `src/game.nim`. It should cooperate with **B-06** (level transition system) — the bounce completes before the fade-out begins.

## Technical Notes

- Characters use `drawX()`, `drawY()`, `drawWidth()`, `drawHeight()` for rendering positions, which incorporate squash/stretch. Face features (F-01) must use these derived values, not raw `x`/`y`/`width`/`height`.
- The renderer already draws characters with a glow halo (3-pass additive). Face features should render on top of the character body but under the glow, so they appear naturally embedded.
- Idle fidgets (F-02) must reset immediately when the player provides input. Check `idleTimer` — it resets to 0 on any movement. The fidget should smoothly decay rather than snapping back.
- For circle approximation (eyes): a 2px radius circle can be approximated by a 4×4 filled rect, which is close enough at this scale. If Pixie's `fillCircle` is available through the render pipeline, prefer that.
- Chroma's `lighten()` and `darken()` work on the HSL lightness channel. Import Chroma in renderer.nim if not already present (it's a project dependency per AGENTS.md).
