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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0073/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0073/attempt-01.last_message.txt\n
### Agent Last Message
```text
aracter.nim`** — Added `celebrateSquash: float` field (default 0.8, set to 0.65 for finale 2x intensity). Updated celebration bounce logic to use this field.

**`src/systems/levels.nim`** — Added `interLevelNarration` strings for levels 25-29. Replaced level 30's 6 individual exits with a single 200x80px shared exit.

**`src/systems/physics.nim`** — Exit detection now checks `exit.sharedExit` in addition to `characterId` matching.

**`src/game.nim`** — Added `finalePhase`, `finaleNarrationRevealed` fields and `FinaleNarrationText` constant. Implemented 4-phase finale in `levelWin` handler: extra hold → typewriter narration → post-narration delay → warm white fade to credits. Removed old level 30 finale from `checkScriptedMoments`. Credits now accepts any key to return to menu.

**`src/systems/renderer.nim`** — Darker overlay during finale narration phases. Enhanced credits with Phase 4: 6 characters side by side with glow + "Thank you for playing" text bar.

**`src/systems/ui.nim`** — Finale narration typewriter text rendering during `levelWin` state when `finalePhase >= 2`.

**`tests/test_scripted_moments.nim`** — Updated tests to match new finale architecture.
```

### Agent Stdout Tail
```text
\n**`src/systems/renderer.nim`** — Darker overlay during finale narration phases. Enhanced credits with Phase 4: 6 characters side by side with glow + \"Thank you for playing\" text bar.\n\n**`src/systems/ui.nim`** — Finale narration typewriter text rendering during `levelWin` state when `finalePhase >= 2`.\n\n**`tests/test_scripted_moments.nim`** — Updated tests to match new finale architecture.","stop_reason":"end_turn","session_id":"07001bd5-b665-4dfe-bf6c-a401211977c8","total_cost_usd":4.392022749999999,"usage":{"input_tokens":83,"cache_creation_input_tokens":108033,"cache_read_input_tokens":5826403,"output_tokens":32128,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":108033,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":83,"outputTokens":32128,"cacheReadInputTokens":5826403,"cacheCreationInputTokens":108033,"webSearchRequests":0,"costUSD":4.392022749999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"4415294a-f3bc-4bca-bc4c-b5acd0e447e2"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m5s

**Review Reasoning:** s` updated consistently ✓

**Finale sequence:**
- Phase 1: 2s extra hold in `levelWin` with `celebrateSquash = 0.65` (2× intensity vs normal 0.8) ✓
- Phase 2: Typewriter at `FinaleNarrationSpeed = 20.0` chars/sec ✓
- `FinaleNarrationText` matches spec exactly ✓
- Phase 3: 1s post-narration hold ✓
- Phase 4: Warm white fade `(255, 250, 240)` over 2.0s tween ✓
- `enterCredits()` called after phase 4 timer ✓

**Credits enhancement:**
- Phase 4 in `renderCredits` with 6 character squares side by side with glow ✓
- "Thank you for playing." text bar above ✓
- Phase 3 now fades out (t > 21.0) before Phase 4 starts at 22s — clean sequencing ✓
- `credits` handler uses `game.state = menu` (any key) instead of enter-only ✓

**State cleanup:** `loadLevel` resets `finalePhase = 0` and `finaleNarrationRevealed = 0` ✓

**Tests:** Updated to match new architecture with appropriate comments ✓

One subtle note: the tween callback in phase 3 sets `transitionPendingNextLevel = false` (preventing the normal next-level load), while `enterCredits()` is called explicitly from the phase 4 timer. This is intentional and correct — it prevents the transition infrastructure from trying to load a non-existent "next level."

The implementation is complete, correct, and well-structured.
Approved. The implementation correctly covers all ticket requirements:

- `interLevelNarration` strings added to levels 25-29 with exact spec text
- `sharedExit: bool` field added to `Exit` type; level 30 replaced 6 individual exits with a single 200×80px shared zone
- Physics and particle emission updated to handle shared exits
- 4-phase finale sequence in `levelWin`: 2s hold with 2× squash bounces (0.65) → typewriter narration at 20 chars/sec → 1s delay → 2s warm white fade `(255, 250, 240)` → credits
- Enhanced credits with Phase 4 showing all 6 characters side by side with glow + "Thank you for playing"
- Any key returns to menu from credits
- Tests updated appropriately

## Merge Queue Success
- Summary: Add Act 5 homecoming narrative (interLevelNarration for levels 25-29), shared exit type for level 30 (single 200x80px zone all characters enter), multi-phase finale sequence (2s hold + 2x squash bounces, typewriter narration at 20 chars/sec, 1s delay, 2s warm white fade to credits), and enhanced credits with 6 characters side by side + "Thank you for playing" text.\n
### Quality Check Output
```text
platform uses sinusoidal ease
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] saveMasterVolume persists volume preference
  [OK] saveMasterVolume clamps above 1.0
  [OK] saveMasterVolume clamps below 0.0
  [OK] migration from old save without windowPreset
  [OK] migration from old save without masterVolume
  [OK] migration preserves preset 0 when fullscreen is true
  [OK] loadSave handles corrupted file gracefully
--- tests/test_screen_effects.nim ---

[Suite] screenEffects
  [OK] initScreenEffects starts with no flash and vignette on
  [OK] triggerFlash activates the flash overlay
  [OK] flash alpha decays over time
  [OK] flash deactivates after duration expires
  [OK] flash uses the specified color
  [OK] flash alpha at midpoint
  [OK] triggerShake delegates to camera
  [OK] triggerShake produces offsets after camera update
  [OK] vignette is active by default
  [OK] vignette can be toggled off
--- tests/test_scripted_moments.nim ---

[Suite] scripted moments
  [OK] level 7: button press triggers celebration bounce
  [OK] level 7: moment does not re-trigger
  [OK] level 7: airborne characters do not bounce
  [OK] level 13: all at exit triggers special narration
  [OK] level 13: does not trigger if not all at exit
  [OK] level 19: Pip near others triggers reunion narration
  [OK] level 19: Pip far from others does not trigger
  [OK] level 30: all at exit triggers finale
  [OK] startGame clears triggered moments
  [OK] loadLevel resets finale state

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 1304
- coding_wall_seconds: 632
- test_wall_seconds: 19
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 1639440

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: overestimated
- brief_summary: Predicted hard, actual was medium with 1 attempt(s) in 21m44s.
