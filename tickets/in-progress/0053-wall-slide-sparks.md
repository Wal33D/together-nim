# Wall slide spark particles

**Area:** visual-effects

Emit trailing sparks while Cara is wall-sliding.

## What to do

### Expose wall-slide state

In `src/systems/physics.nim`, Cara already has wall-slide logic (wall-touch detection, vy cap at 120). Ensure the character state has a `wallSliding: bool` field that is set to `true` while Cara is:
- Airborne (not grounded)
- Touching a wall on either side (AABB adjacent to a platform side)
- Player is holding input toward the wall

If `wallSliding` doesn't exist yet as a field, add it to the `Character` type in `src/entities/character.nim` (or wherever character state lives) and set it in `src/systems/physics.nim`.

### Spark emission

In `src/game.nim` (or the main update loop), while `wallSliding` is true, call a new `emitWallSpark` proc each frame.

Add `emitWallSpark` to `src/systems/particles.nim`:
- Emit 2 particles per call
- Spawn position: contact edge between Cara and the wall — top of the contact zone
  - If wall is to the right: `x = charX + charW`, `y = charY + rand(charH * 0.5)`
  - If wall is to the left: `x = charX`, `y = charY + rand(charH * 0.5)`
- Velocity: slight downward drift (matching Cara's slide speed) + small random horizontal scatter (±15 px/s)
- Color: bright white with slight yellow tint — `(255, 255, 204)`
- Size: 2–3px
- Lifetime: 0.15s (fast fade)

## Files

`src/systems/particles.nim`, `src/systems/physics.nim`, `src/game.nim`

## Testing

Visual: play as Cara, jump and hold toward a wall — sparks trail down from the contact point while sliding. Stop pressing toward the wall — sparks stop. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0053-wall-slide-sparks

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 16
- reasoning: Touches 3-4 files but wall-slide logic already exists in physics.nim and particle system is extensible; main work is adding a bool field, a new emitter proc, and a conditional call — straightforward with low integration risk, one attempt expected.
