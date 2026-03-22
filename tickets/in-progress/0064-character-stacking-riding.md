# Character stacking and riding

**Area:** character-collision
**Depends:** 0063

After characters can collide (0063), make a character standing on another character ride that character when it moves.

## What exists

After 0063, characters can land on each other and `grounded` is set correctly. But a character standing on another character does not follow it when the base moves horizontally — there is no riding relationship tracked.

## What to do

**Add field to `Character`:**
- `ridingCharacterId: int` — index into `game.characters` of the character being stood on; -1 means not riding anyone.

**Detect riding relationships** (after the character-character collision pass in `updatePhysics()`):
- Clear `ridingCharacterId = -1` for all characters each frame.
- For each unique pair, a character is "riding" another when:
  1. Its `grounded = true` (was pushed upward in the collision pass).
  2. Its bottom edge (`y + height`) is within 2px of the other character's top edge (`y`).
  3. Their horizontal extents overlap (`x < other.x + other.width` and `x + width > other.x`).
- Set the upper character's `ridingCharacterId` to the lower character's index.

**Carry riders:**
After resolving physics for all characters, apply horizontal carry:
- Process characters sorted by Y descending (highest Y = lowest on screen = base first).
- For each character that moved horizontally this frame (|dx| > 0), find any character whose `ridingCharacterId` equals this character's index and apply the same dx to that rider.
- This propagates up multi-level stacks: if Pip rides Luca who rides Bruno, moving Bruno → Luca dx applied, then Luca → Pip dx applied (because Luca's ridingCharacterId is now updated and Pip rides Luca).

**Grounded state:** A character whose `ridingCharacterId != -1` is considered grounded (can jump, resets jump count).

**Files:** `src/systems/physics.nim`, `src/entities/character.nim`

## Testing

`make test` — add unit tests:
1. Stack Pip on Bruno, move Bruno right 50px this frame; verify Pip also moved right 50px and `ridingCharacterId` is set.
2. Three-character stack (Pip on Luca on Bruno): move Bruno, verify all three move together.
3. Pip on Bruno, Pip jumps: verify `ridingCharacterId` clears and Pip is no longer riding.
4. Characters standing side-by-side (not on top): verify no riding relationship is set.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0064-character-stacking-riding

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change with well-specified riding detection and carry propagation logic; existing moving-platform riding pattern to follow reduces risk, but multi-level stack propagation ordering and 4 unit tests add moderate complexity.
