# Character switch flourish

**Area:** visual-effects

Add a white flash ring on the newly active character and a brightness dim on the previously active character when switching.

## What to do

### Ring particle type

Add an expanding ring particle to `src/systems/particles.nim`:

```nim
type
  RingParticle* = object
    x*, y*: float
    baseW*, baseH*: float    # character dimensions at spawn
    life*, maxLife*: float
    color*: Color
```

The ring renders as a rect outline (not filled) that expands from character size to 2× over its lifetime, while alpha fades 1.0→0.0.

Add `ringParticles: seq[RingParticle]` to `ParticleSystem`.

Add:
- `emitSwitchRing(system, x, y, w, h, color)` — spawns 1 `RingParticle`
- `updateRingParticles(system, dt)` — advance life, remove dead rings

In the renderer, draw ring particles as rect outlines (4 line-rects or Boxy stroke rect) after drawing characters.

### On character switch

In `src/game.nim` (or wherever `activeCharacter` changes):
1. Call `particles.emitSwitchRing(newChar.x, newChar.y, charW, charH, white)`
2. Store previous active character index; in renderer, dim it:
   - Apply a darkening overlay to the previous character rect using chroma's `darken(charColor, 0.2)` for 0.3s
   - Track `charDimTimer: float` — decrements each frame; while > 0, use dimmed color; when ≤ 0, restore

### Sound

Play `soundCharSwitch` (already defined in `src/systems/audio.nim`) on character switch.

## Files

`src/systems/particles.nim`, `src/systems/renderer.nim`, `src/game.nim`

## Testing

Visual: press 1–6 to switch characters. A white ring expands and fades on the newly active character. The previously active character dims briefly. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0057-character-switch-flourish

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change (particles, renderer, game) adding a new particle type, emit/update logic, dim timer, and sound trigger — moderate complexity with clear spec, likely one attempt.
