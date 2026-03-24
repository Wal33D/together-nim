# Area J — Character Combo Interactions

**Goal:** Specific character pairings unlock special interactions, rewarding cooperation and discovery. Each combo is a unique physics event that emerges from the characters' existing abilities when used together.

**Priority:** High — combos add depth to the stacking/proximity mechanics and reward players who experiment with character combinations. All tickets depend on E-02 (stacking, complete).

---

## Current State

**Character-character collision:** `src/systems/physics.nim` (345 lines) implements character-character AABB collision and stacking/riding (E-01, E-02 complete). Characters are solid to each other. `ridingCharacterId: int` field on Character tracks who is standing on whom. Moving characters carry riders.

**Per-character abilities:** Physics system handles unique abilities per character:
- Pip (doubleJump): mid-air second jump
- Luca (floatAbility): reduced fall speed while holding jump
- Bruno (heavy): activates weight-sensitive buttons
- Cara (wallJump): jump off vertical surfaces, wall-slide vy capped at 120 px/s
- Felix (coyoteTime): extended grace window after walking off edge
- Ivy (gracefulFall): reduced terminal velocity

**Audio system:** `src/systems/audio.nim` (589 lines) has procedural synthesis with `SoundKind` enum, 16-voice effect mixer, per-act tonal palettes. No combo-specific audio exists.

**Particle system:** `src/systems/particles.nim` (328 lines) has 14 emission types including ring particles. No combo-specific particle effects exist.

No combo interaction system, pair detection, or override mechanics exist in the codebase.

---

## Tickets

### J-01 · Combo interaction system `[high]`

**Depends on:** E-02 (stacking/riding — complete)

**What to do:**
- Add a combo interaction framework to `src/systems/physics.nim`:
  - After the normal jump check, inspect whether the active character is stacked on (`ridingCharacterId != -1`) or adjacent to (<40px gap) a specific partner character
  - Check against a hardcoded table of combo pairs: (Pip, Bruno), (Cara, Luca), (Felix, Ivy)
  - If a combo condition is met on jump input, override the normal jump with the combo move's physics response
  - Only one combo can be active at a time — track `comboActive: bool` and `comboCooldown: float` (0.5s) in game state
  - Combo cooldown prevents spam: after a combo triggers, 0.5s must pass before another can fire
- **Combo availability indicator:** When two characters are in valid combo position (stacked or adjacent with correct pairing), emit a subtle sparkle between them:
  - 2 particles per second, mixed colors of both characters
  - Small (2px), low alpha (0.3), short life (0.4s)
  - Create `emitComboReady(x, y, color1, color2)` in particles.nim
- Add `comboActive: bool`, `comboCooldown: float` fields to game state
- Combo pair table: compile-time array of `(ability1, ability2)` tuples mapping to combo procs

**Files:** `src/systems/physics.nim`, `src/game.nim`, `src/systems/particles.nim`, `src/entities/character.nim`

**Testing:** Place Pip on top of Bruno. Verify sparkle particles appear between them indicating combo is ready. Jump — combo fires. Wait less than 0.5s and try again — combo blocked by cooldown.

---

### J-02 · Pip-Bruno super bounce `[high]`

**Depends on:** J-01

**What to do:**
- When Pip stands on top of Bruno and jumps, launch Pip with 1.5x normal jump velocity (-675 px/s instead of -450 px/s):
  - Detection: active character is Pip, `ridingCharacterId` points to Bruno
  - Override Pip's vy with `JumpVelocity * 1.5`
  - Pip can still double-jump after the super bounce for extreme height
- **Bruno reaction:** Bruno does a heavy squash animation (squashX=1.3, squashY=0.7, 0.15s recovery via ease-out-elastic) — he absorbs the impact and acts as the launchpad
- **Particles:** Emit 10 particles from the contact point (Bruno's top / Pip's bottom) in a mix of pink (#FF6B9D) and brown (#6B4423):
  - Fan upward in 90-degree arc, velocity 100-200 px/s, life 0.4s
  - Create `emitSuperBounce(x, y)` in particles.nim
- **Audio:** Combined spring+thud sound via procedural synthesis:
  - Layer 1: low thud at 100Hz, 30ms, amplitude 0.08
  - Layer 2: pitch-up sweep 300-700Hz, 50ms, amplitude 0.06
  - Add `soundSuperBounce` to `SoundKind`
- This is the signature combo — designed into multiple Act 3-5 puzzles as a core vertical reach mechanic

**Files:** `src/systems/physics.nim`, `src/systems/particles.nim`, `src/systems/audio.nim`, `src/entities/character.nim`

**Testing:** Stack Pip on Bruno, jump. Verify: Pip launches significantly higher than normal, Bruno squash animation plays, particles burst upward, combined sound plays. Pip can double-jump after super bounce for maximum height.

---

### J-03 · Cara-Luca wall-float relay `[medium]`

**Depends on:** J-01

**What to do:**
- When Cara is wall-sliding and Luca is directly below her (within 60px horizontally, any vertical distance below), Luca's float ability extends upward to slow Cara's wall-slide descent to 50% speed:
  - Detection: Cara is in wall-slide state (touching wall + falling, vy capped at 120 px/s), Luca is positioned below Cara and within 60px horizontal alignment
  - Effect: while link is active, Cara's wall-slide vy cap reduces from 120 px/s to 60 px/s
  - Link breaks when Cara leaves the wall or Luca moves >60px out of horizontal alignment
- **Visual feedback:**
  - Luca glows brighter while the link is active (glow alpha multiplied by 1.5)
  - A faint updraft line connects them: 2px wide, blended color of Luca's yellow and Ivy's teal, 40% alpha, gentle wave animation (sine offset on X, 2px amplitude, 3s period)
  - Both characters' glows pulse in sync while connected (shared sine phase)
  - Render the connection line in renderer.nim after characters, before UI
- This lets Cara reach higher walls by sliding down more slowly while Luca floats below as an anchor — a vertical relay where one character's ability augments another's

**Files:** `src/systems/physics.nim` (wall-slide speed modification), `src/systems/renderer.nim` (connection line, glow boost)

**Testing:** Position Luca below Cara while Cara wall-slides. Verify: Cara descends noticeably slower, connection line visible, Luca glows brighter. Move Luca away — effect breaks, Cara resumes normal slide speed.

---

### J-04 · Felix-Ivy graceful landing `[medium]`

**Depends on:** J-01

**What to do:**
- When Felix and Ivy land simultaneously (within 0.15s of each other — both transitioning from airborne to grounded in a short frame window):
  - Detection: track `lastLandingTime: float` per character. On any character landing, check if the other character in the pair landed within 0.15s.
  - Effect: both get a brief invulnerability window (0.5s) — add `invulnTimer: float` field to Character, hazard collision skipped while > 0
  - Visual: golden ring expands from the midpoint between them (use ring particle system, gold color #FFD700, 0.3s life, expands from 20px to 80px radius, fades out)
  - Both characters' glows intensify to 2x for the invulnerability duration (multiply glow alpha by 2.0 while invulnTimer > 0)
  - Audio: harmonic chime — Felix's note + Ivy's note as a perfect fifth interval via procedural synthesis (two simultaneous tones, 60ms, triangle wave, amplitude 0.08)
  - Add `soundGracefulLanding` to `SoundKind`
- Add `invulnTimer: float` and `lastLandingTime: float` fields to Character
- Rewards keeping the patient one and the graceful one together — they're natural partners

**Files:** `src/systems/physics.nim` (landing detection, invulnerability), `src/systems/audio.nim` (harmonic chime), `src/systems/particles.nim` (golden ring), `src/entities/character.nim` (new fields)

**Testing:** Drop Felix and Ivy from the same height so they land together. Verify: golden ring expands, glows intensify, brief invulnerability (walk through a hazard within 0.5s without dying). Land one significantly before the other — no combo triggers.

---

## Dependency Graph

```
E-02 (Stacking) ✓ ── J-01 (Combo system) ──┬── J-02 (Pip-Bruno super bounce)
                                              ├── J-03 (Cara-Luca wall-float relay)
                                              └── J-04 (Felix-Ivy graceful landing)
```

All tickets depend on J-01. J-01 depends on E-02 (complete).

## Cross-Area Dependencies

- **J-01** depends on **E-02** (stacking/riding, complete) — combo detection uses the same `ridingCharacterId` and proximity data.
- **J-02** (Pip-Bruno super bounce) pairs with **B-09b** (landing squash, partially complete) — Bruno's squash animation uses the same squashX/squashY fields. Also pairs with **C-08b** (landing shake) — Bruno's squash could trigger a small shake.
- **J-03** (Cara-Luca relay) modifies Cara's wall-slide physics, which is in the same code path as **C-04** (wall spark particles, complete) — wall sparks should still emit during the slowed slide.
- **J-04** (Felix-Ivy graceful landing) adds invulnerability timing that interacts with hazard collision in physics.nim. Must not conflict with **D-13** (checkpoint respawn) or **C-07** (death dissolve, complete).
- **J-02** (super bounce) is designed into Act 3-5 puzzle levels per **H-06** (difficulty design). Levels requiring Pip+Bruno vertical reach should exist.
- Combo audio (J-02, J-04) extends the `SoundKind` enum alongside **D-05** (per-character jump sounds) and **D-11** (interactive element sounds).
- **G-02** (harmonic proximity audio) can share character note mappings with **J-04** (graceful landing chime).
- Combo particles use existing particle system patterns from **C-03** (jump burst, complete) and **C-09** (switch ring, complete).

## Technical Notes

- Combo detection runs after the normal jump check in physics.nim. The check is: `if activeChar.ability == X and ridingPartner.ability == Y` — simple pair lookup, no complex system needed.
- The 0.5s cooldown prevents combo-spamming in tight puzzle sequences. Track `comboCooldown` in game state, decrement by dt each frame.
- Pip-Bruno super bounce (J-02): the 1.5x multiplier (-675 px/s) combined with double-jump gives Pip a theoretical max height of ~460px — enough to clear Bruno(40) + 4 character heights. Level designers should account for this reach.
- Cara-Luca relay (J-03): the connection line is purely visual. The physics effect (halved wall-slide speed) is just a conditional cap in the wall-slide code. No new physics concepts needed.
- Felix-Ivy graceful landing (J-04): the 0.15s window is ~9 frames at 60fps. Use absolute time comparison (`game.elapsedTime - char.lastLandingTime < 0.15`), not frame counting, for consistency across frame rates.
- `invulnTimer` (J-04): decremented by dt each frame. Hazard collision check: `if char.invulnTimer <= 0: checkHazards()`. Simple guard.
- Combo sparkle indicator (J-01): 2 particles/s is very light. One particle every 0.5s alternating between the two character colors.
- Per AGENTS.md: use bumpy for proximity/AABB checks, vmath for position math. Combo constants (velocities, cooldowns) defined in `src/constants.nim`.
