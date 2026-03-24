# Act 5 homecoming narrative and finale

**Area:** friendship-narrative
**Depends:** 0070

Add narration for levels 25-29, a shared exit for level 30, and the final celebration/credits sequence.

## What exists

After 0070, `Level` has `interLevelNarration` and `storyBeat` state exists. `src/game.nim` has a `credits` state. The level win tween uses `transitionColor` and `transitionAlpha`. Levels 25-30 are planned in tickets 0025/0026 but may not yet exist — this ticket focuses on the narrative elements layered on top of those levels.

## What to do

**Level narration strings (add to levels 25-29 when they are created; define them here):**
- L25 `interLevelNarration`: "They had been apart. The silence was unbearable."
- L26 `interLevelNarration`: "Every wall they passed reminded them of someone who could climb it."
- L27 `interLevelNarration`: "The heavy switches. The high ledges. The long falls. Each one a memory of a friend."
- L28 `interLevelNarration`: "They were closer now. They could almost feel each other."
- L29 `interLevelNarration`: "One more. Just one more."

**Level 30 — shared exit:**
- The level (created by tickets 0025/0026) needs a single large exit zone (e.g., 200×80px) where `characterId = ""` means all characters can enter it. Add `sharedExit: bool` to the `Exit` type in `src/entities/level.nim` — a shared exit counts as "exited" for any character who enters it.
- Detect win: when all characters are in the shared exit zone.

**Finale sequence (triggered on level 30 win detection):**
- Hold `levelWin` state for 2s extra (double the normal win timer).
- Each character plays the happy bounce (ticket 0069) at 2× squash intensity (`squashY = 0.65`).
- After 2s: display final narration typewriter (20 chars/sec) on a dark overlay: "They were different shapes. Different sizes. Different colors. But they had found each other in the dark, and the dark wasn't dark anymore. Together, they were home."
- After narration completes + 1s: fade to warm white over 2s (`transitionColor = (255, 250, 240)`, tween duration 2.0s instead of the usual 0.4s).
- Then transition to `credits`.

**Credits enhancement:** in `renderCredits()` in `src/systems/renderer.nim`, after the finale, place all 6 character rects side by side in the center of the screen (using their color and glow) with "Thank you for playing." text above them. Any key returns to menu.

**Files:** `src/entities/level.nim` (sharedExit field), `src/game.nim` (finale sequence), `src/systems/renderer.nim` (enhanced credits)

## Testing

Play level 30 (once created). Verify all 6 must be in the shared exit. Verify 2s hold, happy bounces, slow typewriter narration, extended white fade, enhanced credits. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0073-act5-homecoming-narrative

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Multi-phase timed finale sequence across 3 files (level.nim, game.nim, renderer.nim) with shared exit detection, coordinated animation timing, slow typewriter narration, extended fade transitions, and enhanced credits rendering — sequencing complexity and cross-module integration likely require 2 attempts.
