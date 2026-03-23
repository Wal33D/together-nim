**Filename:** 0138-f04a-slow-motion-beat.md
**Title:** F-04a · Level complete slow-motion beat
**Area:** emotional-expression
**Priority:** high

## Description

When all characters reach their exits, trigger a brief slow-motion beat before the celebration sequence begins.

**What to implement:**

1. Add `dynamicTimeScale: float` to the game state in `src/game.nim` (initialize to `1.0`). This is a runtime multiplier — distinct from the global `FIXED_TIMESTEP` constant.
2. In the game loop update, multiply `dt` by `dynamicTimeScale` before passing it to physics/animation systems.
3. On level win trigger (when all characters reach exits): set `dynamicTimeScale = 0.5`. After 0.4s, restore it to `1.0` for the celebration sequence.
4. Track elapsed slow-motion time with a `slowMotionTimer: float` field; decrement each frame and reset `dynamicTimeScale` when it reaches zero.
5. Total celebration sequence (slow-motion + bounces) should complete within ~1.0s before handing off to the level transition.

**Files:** `src/game.nim`

**Testing:** Complete a level — verify there is a noticeable brief slow-motion pause before celebration bounces and particles begin.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0138-emotional-expression

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file change in src/game.nim adding two float fields and simple timer logic to an existing win trigger path, with clear insertion points described in the area context.
