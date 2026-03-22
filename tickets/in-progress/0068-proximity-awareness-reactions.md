# Proximity awareness reactions

**Area:** emotional-expression
**Depends:** 0066

Characters within 80px of each other lean toward each other, track with their eyes, and brighten slightly.

## What exists

After ticket 0066, characters have eyes with pupils that shift based on `facingRight`. No inter-character proximity awareness exists in the renderer or game update loop.

Characters have `contentment: float` which currently only responds to exit proximity.

## What to do

**Add fields to `Character` in `src/entities/character.nim`:**
- `proximityLean: float` — current horizontal lean offset in pixels (0 = none, max 2px).
- `proximityTarget: int` — index of nearest character (-1 if none within 80px).

**In `src/game.nim` update loop (playing state),** after physics and before animation:
- For each character, find the nearest other non-dying/non-respawning character.
- If within 80px: compute target lean = `2.0 * (1.0 - distance / 80.0)` directed toward the nearest character.
- If beyond 80px: target lean = 0.
- Lerp `proximityLean` toward target at 3.0/s.
- Set `proximityTarget` to the nearest character's index (or -1).

**In `src/systems/renderer.nim`,** when rendering a character:
- Offset the draw position by `ch.proximityLean` horizontally (toward `proximityTarget`).
- **Eye direction override:** if `ch.proximityTarget != -1`, compute direction to that character's center; shift pupils that way instead of the default facing-direction shift.
- **Color brighten:** if `ch.proximityTarget != -1`, increase the character's draw color lightness by `5% * (1.0 - distance/80.0)` using Chroma `lighten()`.

**Files:** `src/entities/character.nim` (new fields), `src/game.nim` (proximity calculation), `src/systems/renderer.nim` (lean, eye direction, color brightness)

## Testing

Move two characters within 80px: verify they lean slightly toward each other and eyes track toward each other. Move them apart: verify lean smoothly returns to 0. Test with 3+ characters: verify each faces the closest one.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0068-proximity-awareness-reactions

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Three-file change with well-specified proximity math, lerping, and renderer adjustments; logic is straightforward but touches game loop integration and eye-direction override which adds moderate complexity — one attempt expected.
