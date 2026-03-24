---
**ID:** 0139
**Filename:** 0139-add-stacking-to-level-22.md
**Title:** Add stacking-gated path to level 22 "Strength"
**Area:** character-collision
**Priority:** medium
**Depends:** 0138
---

## Context

After introducing 2-character stacking in level 17, the campaign needs a second stacking moment in Act 4 (levels 21-24) to reinforce the mechanic before the finale. Level 22 "Strength" (`src/systems/levels.nim`) features all six characters and carries the narration "Strength was not size. Bruno had always known this." — thematically perfect for Bruno serving as a physical foundation.

## Task

Modify the `level22` constant in `src/systems/levels.nim` to add one stacking-gated element:

1. Add a high platform (e.g. around `y: 280.0`) reachable only by Pip standing on Bruno (Bruno 40px + Pip's jump clears ~120px from Bruno's top = effective reach of ~240px above ground; set target platform bottom at ~230-240px from ground, i.e. `y: 240.0`).
2. Place Pip's exit on that high platform (move her current exit from the ground cluster).
3. Ensure Bruno remains on the ground near the high platform so he can serve as a base; his exit stays at ground level.
4. The remaining 4 characters (Luca, Cara, Felix, Ivy) keep their existing paths unmodified.
5. Adjust `starChallenge.timeTarget` upward by ~20s.

Do not restructure the entire level — only add the one platform + relocate Pip's exit. Keep all existing hazards, buttons, and doors intact.

## Verification

- Pip cannot reach her exit without stacking on Bruno.
- All other characters (Luca, Cara, Felix, Ivy, Bruno) can reach their exits via existing routes.
- Existing button/door/hazard mechanics still work.
- Narration displays correctly.

**Files:** `src/systems/levels.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0142-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file modification to an existing level constant in levels.nim — adding one platform, relocating one exit, and bumping a timer — with 35 existing level definitions (including 5 stacking levels) as clear templates, no cross-module changes or new logic.
