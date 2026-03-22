# Narration system expansion

**Area:** friendship-narrative

Expand the narration model to support inter-level story beats, contextual trigger narration, and a `storyBeat` game state for between-level narrative screens.

## What exists

`src/game.nim` has a narration system with `narrationText`, `narrationRevealed`, `narrationTimer`, and `narrationActive` fields. Per-level narration is set from `level.narration` on load and revealed as a typewriter effect. There is no inter-level narration, no trigger-based narration, and no dedicated story-beat screen.

`src/entities/level.nim` has a single `narration: string` field. `src/game.nim` has states: menu, playing, paused, levelWin, credits, actTitle.

## What to do

**Extend `Level` in `src/entities/level.nim`:**
- Add `interLevelNarration: string` — text shown between levels on a dark screen before the next level loads.

**Add to `src/game.nim`:**
- Add `storyBeat` to `GameState` enum.
- Add `storyBeatText: string`, `storyBeatRevealed: int`, `storyBeatTimer: float` to `Game`.
- Add `charactersMet: set[int]` to `Game` — bitmask of character indices that have been introduced. Derived from `currentLevel` (not persisted): set bits 0..k-1 for the first k characters introduced based on the intro level table (Pip=always, Luca from level 5, Bruno from level 6, Cara from level 8, Felix/Ivy from level 13).
- Enter `storyBeat` state after the level-win fade completes (`transitionPendingNextLevel`) if the next level has `interLevelNarration`:
  - Set `storyBeatText = nextLevel.interLevelNarration`, `storyBeatRevealed = 0`, `storyBeatTimer = 0`.
  - Load the next level data but stay in `storyBeat` state; transition to `playing` when player presses space/enter.
- In the `storyBeat` update: tick typewriter reveal (same rate as normal narration, ~40 chars/sec). On space/enter: complete reveal instantly on first press; on second press (or if already fully revealed), transition to `playing`.

**Extend `src/systems/ui.nim`:**
- Render the story-beat screen: full black background, narration text centered in the upper half, small "Press Space to continue" prompt fading in after text is fully revealed.

**Add inter-level narration to level 5** (Luca's intro) as a test: `interLevelNarration: "Something yellow drifted down from above. It fell slowly, as if gravity were just a suggestion."` This verifies the feature end-to-end.

**Files:** `src/entities/level.nim`, `src/game.nim`, `src/systems/ui.nim`

## Testing

Complete level 4; verify story-beat screen appears with typewriter text. Press space once: text completes instantly. Press space again: level 5 loads. Complete level 5: verify no story beat (no `interLevelNarration` on level 6 by default). `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0070-narration-system-expansion

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file change across 3-4 files adding a new game state with typewriter reveal and transition logic, but the patterns (narration typewriter, actTitle state) already exist in the codebase and the ticket is highly prescriptive, so one attempt is likely with a small chance of a retry on transition integration.
