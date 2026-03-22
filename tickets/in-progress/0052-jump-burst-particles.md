# Jump burst particles

**Area:** visual-effects

Rework the existing `emitJump` in `src/systems/particles.nim` to produce a downward-fanning burst matching the spec. Add a double-jump variant for Pip.

## What to do

### Replace `emitJump`

The current `emitJump` emits 4 particles with an upward bias. Replace with a downward-fanning burst:
- Count: 6–8 particles
- Spawn at character foot position (center-bottom: `charX + charW/2, charY + charH`)
- Fan direction: 120-degree arc aimed **downward** (centered on 270° / straight down)
- Velocity: random 80–150 px/s per particle
- Lifetime: 0.3s with linear fade-out (alpha = `life / maxLife`)
- Color: blend character color 70% with white 30% — `chroma.mix(charColor, white, 0.3)` or manual `r = charR * 0.7 + 255 * 0.3`
- Particle size: 3–5px rects

### Add `emitDoubleJump`

For Pip's double-jump (caller passes `isDoubleJump = true` or call a separate proc):
- Count: 10 particles
- Spread: 160-degree arc (wider, more dramatic)
- Same velocity range, lifetime, color as regular jump burst

### Caller update

In `src/game.nim` (or wherever jump events are dispatched), call `emitJump` or `emitDoubleJump` at the moment the character leaves the ground. Pass foot position and character color. For Pip's second jump, call `emitDoubleJump` instead.

## Files

`src/systems/particles.nim`, `src/game.nim`

## Testing

- Jump with any character: 6–8 particles fan downward from feet, fade over 0.3s, slightly whitened color
- Double-jump with Pip: 10 particles, wider spread
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0052-jump-burst-particles

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change (particles.nim + game.nim) with well-specified particle math, extending an existing small system with new emitter procs and caller wiring — straightforward but requires coordinating spawn positions and fan angles correctly.
