---
**ID:** 0140
**Filename:** 0140-verify-bonus-levels-31-35.md
**Title:** Verify stacking bonus levels 31-35 are completable and narration works
**Area:** character-collision
**Priority:** medium
---

## Context

Levels 31-35 are defined in `src/systems/levels.nim` and included in `allLevels` (the full 35-level array). The game's `nextLevel` proc in `src/game.nim` advances sequentially, so players reach level 31 after completing level 30 "Together" (the emotional finale), and reach credits after level 35. These levels require stacking to complete — they should now be reachable by players who learned stacking in levels 17 and 22.

## Task

Play through each of the five stacking bonus levels and verify:

### Per-level checks (levels 31-35):

| Level | Name | Characters | Required mechanic |
|-------|------|-----------|-------------------|
| 31 | Shoulders | Bruno, Pip | Pip stacks on Bruno to reach high ledge; presses button to open Bruno's door |
| 32 | Towers | Bruno, Luca, Pip | Triple stack: Bruno base → Luca middle → Pip top |
| 33 | Shoulders (variant) | Bruno, Pip | Simpler 2-char stack variant |
| 34 | Carried | Bruno, Luca, Pip | Stack on moving platform over spike chasm |
| 35 | Summit | Bruno, Luca, Pip | Stack over spike gap + vertical exits |

For each level, confirm:
1. **Completability**: All characters can reach their respective exits.
2. **Stacking gating**: The level cannot be completed without stacking (remove intermediate platforms that would allow bypassing).
3. **Narration**: The level narration string displays at level start. Expected strings:
   - L31/L33: "Bruno held steady. He knew they needed him exactly where he was."
   - L32/L35: "Pip had never been this high. She could see everything from up here."
   - L34: "They didn't always need the same things. But right now, they needed each other."
4. **Button/door in L31**: Bruno's door opens only after Pip presses the button from the high ledge.
5. **Moving platform in L34**: Stack stays intact while riding the moving platform across the chasm.

### Fix any issues found:

- If a level can be completed without stacking, adjust platform heights or remove bypass geometry.
- If narration is missing or incorrect, fix the `narration` field in the level constant.
- If a level is uncompletable, fix the geometry (platform positions, exit placement).

Do not change level IDs, character lists, or the `allLevels` array.

**Files:** `src/systems/levels.nim`

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0143-character-collision

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file verification and fixes across 5 level definitions in levels.nim, but requires careful geometric reasoning about platform heights, stacking requirements, and narration string correctness for each level.
