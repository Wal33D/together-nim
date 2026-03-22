# Idle personality animations

**Area:** emotional-expression

Each character plays a unique fidget animation after being idle for >2 seconds.

## What exists

`src/entities/character.nim` has `idleTimer: float` (incremented each frame) and `idleSway()` (gentle sine oscillation when grounded and slow). All characters use the same idle behavior — no per-character personality fidgets.

`squashX`, `squashY` fields drive squash/stretch deformation in the renderer.

## What to do

**Add field to `Character`:**
- `idleFidgetTimer: float` — initialized to `character index * 0.5` in `newCharacter()` so characters don't all fidget at the same moment.

**In `updateAnimation()` in `src/entities/character.nim`,** when `idleTimer > 2.0`, apply per-ability fidget logic:

- **Pip (doubleJump):** small bounce — every 3s, set `squashY = 0.9`, let the existing squash recovery lerp it back. Purely visual, no position change.
- **Luca (floatAbility):** dreamy side-sway — add `2.0 * sin(idleTimer * 1.5)` px horizontal offset stored in a new `idleOffsetX: float` field (applied in renderer, not physics).
- **Bruno (heavy):** weight shift — `squashX` oscillates between 0.97 and 1.03 over a 4s period using `sin(idleTimer * PI / 2.0) * 0.03`.
- **Cara (wallJump):** look-around — store a `lookDir: int` field cycling -1 → +1 → 0 every 1s; the renderer uses this to override pupil offset if faces (ticket 0066) are implemented.
- **Felix (coyoteTime):** slow blink — every 5s, set a `blinking: bool = true` for 0.2s, then clear it. The renderer skips eye rendering when `blinking = true`.
- **Ivy (gracefulFall):** breathing — `squashY` oscillates ±0.02 on a 3s sine period.

**Stagger:** set `idleFidgetTimer = characterIndexInLevel * 0.5` when loading a level (in `newCharacter()` or `loadLevel()`).

**Reset:** all fidget state resets to default when `idleTimer` resets to 0 (on any input/movement).

**Files:** `src/entities/character.nim` (new fields + fidget logic), `src/systems/renderer.nim` (apply `idleOffsetX`, skip eyes when `blinking`, use `lookDir` for pupils if F-01 done)

## Testing

Let all 6 characters sit idle for 5+ seconds. Each should exhibit a distinct behavior. After moving a character, its fidget should stop immediately (idleTimer resets). `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0067-idle-personality-animations

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Well-specified two-file change adding 6 per-character fidget behaviors with clear formulas, plus renderer integration for visual offsets/blink/lookDir — moderate logic spread but low integration risk, one attempt expected.
