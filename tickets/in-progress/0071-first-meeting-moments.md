# First-meeting character introductions

**Area:** friendship-narrative
**Depends:** 0070

When a new character appears for the first time, pause gameplay briefly and display an introduction narration with an intensifying glow.

## What exists

After 0070, `Game` has `charactersMet: set[int]` tracking which characters have been introduced, and `storyBeat` is available for story screens. The level-win transition uses `transitionPool` tweens. `src/systems/camera.nim` has `snapCamera()` and `queueSnap()`.

## What to do

**Intro detection (in `loadLevel()` or at start of first `playing` update after load):**
- Check if any character in the level's `characters` list is not yet in `charactersMet`.
- If so, schedule an intro sequence for each new character (in level order), with a 1s gap between multiple intros.

**Intro sequence (using a new `introTimer: float` and `introCharacterIdx: int` in `Game`):**
- 2s after level starts: freeze physics (`gameFrozen: bool = true`) for 1.5s.
- Snap camera to the new character's position.
- Tween the new character's glow from 0 to 2× normal intensity over 0.5s (use `introGlowBoost: float` field on `Character`, applied as an additive alpha multiplier in renderer).
- Display intro narration text (typewriter, using the existing narration system fields).
- After narration completes + 0.5s: unfreeze physics (`gameFrozen = false`), mark character as met in `charactersMet`.

**Physics freeze:** add `gameFrozen: bool` to `Game`. In `update()`, skip the physics pass and animation updates when `gameFrozen = true` (still update tweens and camera).

**Introduction narration per character (add to `src/systems/levels.nim` as a lookup proc or constant):**
- Luca: "Something yellow drifted down from above. It fell slowly, as if gravity were just a suggestion. Luca had always been a dreamer."
- Bruno: "The ground shook — gently. A large brown shape stood at the bottom, solid as stone. Bruno didn't need to move fast. He just needed to be there."
- Cara: "A flash of pink darted up the wall. No ledge was too high, no surface too smooth. Cara climbed where others couldn't even look."
- Felix: "Tan and patient, Felix stood at the edge without falling. Others rushed and stumbled. Felix simply... waited."
- Ivy: "Teal and gentle, Ivy floated down like a leaf. Where others crashed, she landed softly. There was no hurry in her descent."

**Do not replay:** check `charactersMet` before triggering — if character is already met, skip.

**Files:** `src/game.nim`, `src/entities/character.nim` (introGlowBoost field), `src/systems/renderer.nim` (apply introGlowBoost to glow alpha)

## Testing

Start level 5 (Luca's first appearance). Verify: gameplay pauses ~2s in, camera snaps to Luca, glow intensifies, narration appears. Resume after narration. Restart level 5: introduction does NOT replay. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0071-first-meeting-moments

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Multi-phase intro sequence state machine across 4 files (game, character, renderer, levels) with timing orchestration, physics freeze integration, camera snapping, glow tweening, and narration coordination — high integration risk likely requiring 2 attempts.
