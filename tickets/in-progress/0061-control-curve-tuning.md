# Control curve tuning — acceleration ramp for horizontal movement

**Area:** audio-gameplay

Add acceleration and deceleration ramps to horizontal movement in `src/systems/physics.nim` so velocity builds up over time rather than jumping to max instantly.

## What to do

### New constants

Add to `src/constants.nim`:
```nim
const
  GroundAccelTime* = 0.08   # seconds to reach max speed from stop
  GroundDecelTime* = 0.05   # seconds to decelerate to stop
  AirControlFactor* = 0.6   # fraction of ground acceleration available in air
```

### Physics update

In `src/systems/physics.nim`, in the horizontal movement section, replace instant velocity assignment with acceleration-based update:

```nim
let maxSpeed = character.maxSpeed  # existing per-character value
let accel = maxSpeed / GroundAccelTime
let decel = maxSpeed / GroundDecelTime
let airFactor = if character.grounded: 1.0 else: AirControlFactor

if inputDir != 0:
  character.vx += float(inputDir) * accel * airFactor * dt
  character.vx = clamp(character.vx, -maxSpeed, maxSpeed)
else:
  # moveToward: reduce vx toward 0 by decel*dt without overshooting
  let step = decel * airFactor * dt
  if abs(character.vx) <= step:
    character.vx = 0.0
  else:
    character.vx -= sign(character.vx) * step
```

This `moveToward` pattern is cleaner than friction multipliers and is frame-rate independent.

### Per-character feel

Each character already has `maxSpeed` — the acceleration times are the same for all characters but their max speeds differ, so faster characters also ramp up faster (same time, higher peak). This preserves distinct feel without extra per-character constants.

### Test all characters

Verify Pip (fast, floaty), Bruno (slow, heavy), Cara (wall-jump), Luca, Mia, Fen each still feel distinct after this change.

## Files

`src/systems/physics.nim`, `src/constants.nim`

## Testing

- `make test` passes (physics tests)
- Manual: run and stop — movement ramps up over ~0.08s, stops over ~0.05s
- Change direction mid-run — brief resistance before reversing
- Jump and steer mid-air — less responsive than ground (60% accel), but still controllable

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0061-control-curve-tuning

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Two-file change with clearly specified constants and a straightforward velocity ramp replacement in physics update — minimal integration risk, one attempt expected.
