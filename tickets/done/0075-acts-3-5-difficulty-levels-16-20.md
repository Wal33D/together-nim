# Acts 3-4 levels 16-20

**Area:** friendship-narrative
**Depends:** 0064

Add levels 16-20 to complete Act 3 and begin Act 4. These levels require stacking (E-02, ticket 0064) and use moving platforms (already implemented).

Note: Levels 21-30 are addressed by tickets 0025 and 0026 (ensure their act labels and narration align with game.nim's act structure: Act 4 = levels 19-24, Act 5 = levels 25-30).

## What exists

`src/systems/levels.nim` has 15 levels (levels 1-15). Level 16-20 are missing. Moving platforms are fully implemented. Character stacking is implemented by tickets 0063/0064.

## What to do

Add levels 16-20 to `src/systems/levels.nim` and include them in `allLevels`.

**Act 3 continuation (levels 16-18) — Challenge theme:**

- **Level 16 "Trust the Base":** Stacking required — Bruno as a stepping stone for Pip and Luca to reach platforms they can't reach alone. A tight platform arrangement forces using Bruno. Narration: "The hardest thing is standing still so others can move."
- **Level 17 "In Motion":** Moving platforms + precise jumps for multiple characters. Multiple routes reward different abilities (Cara's wall jump, Luca's float). Narration: "Movement is not always forward. Sometimes it is together."
- **Level 18 "The Capstone":** Combined stacking + moving platforms. All 3 characters (pip, luca, bruno) must cooperate: stack on a moving platform to reach a high exit. Harder timing. Narration: "They had learned to trust each other. Now they had to trust the moment."

**Act 4 start (levels 19-20) — Separation theme:**

- **Level 19 "Two Worlds":** Pip and Bruno on opposite sides of the level, separated by a wide gap. Each side has a button only reachable from that side, which opens a door for the other character. They must cooperate to open each other's paths. All 6 characters: split 3+3 across the gap. Narration: "They were apart. The world felt wrong like that."
- **Level 20 "Narrow Paths":** Tight corridors that require specific abilities — Cara must wall-jump through a vertical shaft, Luca must float slowly through a low gap, Bruno can press a heavy button to open the final door. Narration: "Each one was made for something specific. Together, they were made for everything."

Follow existing level patterns in `src/systems/levels.nim`. Each level must be completable — trace every character's path to their exit before finalizing.

**Files:** `src/systems/levels.nim`

## Testing

`make test` passes. Each new level compiles and `allLevels` is updated (now 20 levels). Visual verification: each level is completable, abilities are meaningfully used, no level is trivially easy or accidentally impossible.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0075-acts-3-5-difficulty-levels-16-20

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change adding 5 level definitions following existing patterns in levels.nim, but requires careful spatial reasoning for platform/exit placement and ensuring each level is completable with the specified mechanics (stacking, moving platforms, split paths).

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0075-acts-3-5-difficulty-levels-16-20/.scriptorium/logs/0075/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0075-acts-3-5-difficulty-levels-16-20/.scriptorium/logs/0075/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **Level 16 "Trust the Base"** — Stacking puzzle: Bruno stands still as a stepping stone so Pip (double-jump) and Luca (float) can reach a high platform at y=270. Button/door adds cooperation.
- **Level 17 "In Motion"** — Two moving platforms (ground-level and upper), stepping stones, and wall-jump pillars. Multiple routes for Pip, Luca, Bruno, and Cara.
- **Level 18 "The Capstone"** — Moving platform crosses a pit; Pip stacks on Bruno while riding to reach a high exit platform. Timing-critical.
- **Level 19 "Two Worlds"** — All 6 characters separated by a gap with a moving platform bridge. Heavy button on left opens right door, regular button on right opens left door.
- **Level 20 "Narrow Paths"** — Cara wall-jumps a vertical shaft (button opens door 1), Luca floats across a hazard gap (button opens door 2), Bruno presses a heavy button (opens final door 3). All 6 exits behind the final door.

`allLevels` updated from 18 to 20. All tests pass.
```

### Agent Stdout Tail
```text
y a gap with a moving platform bridge. Heavy button on left opens right door, regular button on right opens left door.\n- **Level 20 \"Narrow Paths\"** — Cara wall-jumps a vertical shaft (button opens door 1), Luca floats across a hazard gap (button opens door 2), Bruno presses a heavy button (opens final door 3). All 6 exits behind the final door.\n\n`allLevels` updated from 18 to 20. All tests pass.","stop_reason":"end_turn","session_id":"92324817-ec3a-456a-837c-c60adf7cb8b0","total_cost_usd":2.8809692499999993,"usage":{"input_tokens":39,"cache_creation_input_tokens":90105,"cache_read_input_tokens":2130186,"output_tokens":50101,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":90105,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":39,"outputTokens":50101,"cacheReadInputTokens":2130186,"cacheCreationInputTokens":90105,"webSearchRequests":0,"costUSD":2.8809692499999993,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ccac78b3-e842-4bc5-9694-b27c089ff89d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 2m0s

## Merge Queue Success
- Summary: Add levels 16-20: Replace placeholder levels 16-18 with ticket-specified designs (Trust the Base, In Motion, The Capstone) featuring stacking puzzles, moving platforms, and multi-route ability challenges. Add levels 19-20 (Two Worlds, Narrow Paths) starting Act 4's separation theme with cross-gap cooperation and ability-specific corridors. Updates allLevels from 18 to 20 levels. All tests pass.\n
### Quality Check Output
```text
 characters are pushed apart horizontally
  [OK] character lands on top of another character
  [OK] dying characters are skipped in collision
  [OK] respawning characters are skipped in collision

[Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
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
- wall_time_seconds: 1026
- coding_wall_seconds: 885
- test_wall_seconds: 2
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 512427

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 17m6s.
