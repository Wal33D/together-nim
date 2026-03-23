---
**ID:** 0138
**Filename:** 0138-introduce-stacking-in-level-17.md
**Title:** Introduce stacking mechanic in level 17 "Trust Fall"
**Area:** character-collision
**Priority:** medium
---

## Context

Levels 31-35 are stacking puzzle bonus levels, but the main campaign (levels 1-30) never requires stacking. Per the spec, stacking should be introduced in Acts 3-4 (levels 13-24). Level 17 "Trust Fall" (`src/systems/levels.nim`) is the ideal candidate: it features exactly Bruno + Pip, and its narration ("Trust was not a feeling. Trust was a choice.") maps directly to the cooperative act of one character standing on another.

Currently Pip's exit is on a platform she can reach via normal jumping. The change makes her exit only reachable by stacking on Bruno.

## Task

Modify the `level17` constant in `src/systems/levels.nim`:

1. Raise Pip's exit platform so it is out of reach via Pip's own jump height (Bruno is 40px tall; Pip's base jump clears ~120px. Place Pip's exit platform at a height that requires Bruno as a step-up — approximately `y: 100.0` instead of `y: 180.0`, with the gap between Pip's max solo jump and the platform bottom).
2. Remove or reposition any intermediate stepping stone that would let Pip bypass stacking.
3. Keep Bruno's exit reachable from ground level (no stacking required for Bruno).
4. Adjust `starChallenge.timeTarget` upward by ~15s to account for coordination overhead.
5. Keep the button/door mechanic intact — Bruno still must press his button to open the door for Pip.

## Verification

- Play the level: Pip cannot reach her exit without standing on Bruno.
- Bruno can exit independently from ground level.
- The door/button mechanic still functions.
- Narration "Trust was not a feeling. Trust was a choice." displays at level start.

**Files:** `src/systems/levels.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0141-character-collision
