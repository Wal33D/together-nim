---
id: "0113"
title: "Add 3-character stack challenge level (Bruno + Luca + Pip)"
filename: "0113-multi-stack-level.md"
**Area:** character-collision
**Priority:** medium
---

## Goal

Add a new level (level 34) to `src/systems/levels.nim` that requires a 3-character stack to complete. Bruno serves as the base, Luca stands on Bruno, and Pip stands on Luca and double-jumps from Luca's head to reach a very high exit. Exits at different heights force the team to disassemble in a specific order.

## Design

**Characters:** `["pip", "luca", "bruno"]`

**Puzzle mechanic:** The combined height of Bruno (40px) + Luca (28px) + Pip (24px) = 92px. From Luca's head (92px above ground), Pip's double-jump adds ~90-100px more, reaching roughly 190px above the ground. A platform at roughly `y: 265` (195px above ground at `y: 460`) is only reachable this way.

**Exit order / heights:**
- Pip's exit: atop the high platform (~`y: 215`, reachable only by the full stack + double-jump)
- Luca's exit: mid-height platform (~`y: 340`, reachable by Luca alone via float-jump or single jump from Bruno's head)
- Bruno's exit: ground level, far side of the level

**Narration:** `"Pip had never been this high. She could see everything from up here."`

**Constraints:**
- No platform within jumping range of the highest exit except the mid-height one (which requires the stack to reach)
- A gap or wall prevents Pip from reaching the high exit without the stack
- The level should be solvable: after Pip exits, Luca can reach her mid platform; after Luca exits, Bruno walks to his ground exit

**Star challenge:** `timeTarget: 75.0`

## Implementation

1. Add `const level34*` to `src/systems/levels.nim` following the existing `Level(...)` pattern.
2. If ticket 0112 has already been applied, change `array[33, Level]` to `array[34, Level]`; otherwise change `array[32, Level]` to `array[34, Level]` (adding both level33 placeholder and level34, or coordinate with 0112). To avoid coupling, append level34 after whatever the current last level is and expand the array size accordingly.
3. Set `secretX/secretY` to a reachable coin position on the high platform.

Follow the `Level(...)` constant syntax used for existing levels (see level17 "Trust Fall" for a two-character cooperation example).

## Verification

- `make test` must pass.
- The level cannot be completed without forming the 3-character stack: Pip's exit is unreachable from the ground or from Luca alone on the ground.
- All three characters can reach their respective exits in a single playthrough.
- Pip's double-jump ability (not any other character's) is what covers the final gap from Luca's head to the high platform.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0115-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Single-file data definition adding a new level constant to levels.nim following well-established existing patterns, with all platform positions and design details fully specified in the ticket.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0115/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0115/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Added level 35 "Summit" to `src/systems/levels.nim` with:
- 3-character stack: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, 24px)
- High platform at y:215 reachable only via full stack + Pip's double-jump
- Mid platform at y:340 for Luca's exit
- Ground-level exit for Bruno on the far side
- Wall and gap preventing shortcuts to the high platform
- Star challenge with 75s time target
- Updated `allLevels` array to 35 and fixed the test assertion
```

### Agent Stdout Tail
```text
ystems/levels.nim` with:\n- 3-character stack: Bruno (base, 40px) + Luca (middle, 28px) + Pip (top, 24px)\n- High platform at y:215 reachable only via full stack + Pip's double-jump\n- Mid platform at y:340 for Luca's exit\n- Ground-level exit for Bruno on the far side\n- Wall and gap preventing shortcuts to the high platform\n- Star challenge with 75s time target\n- Updated `allLevels` array to 35 and fixed the test assertion","stop_reason":"end_turn","session_id":"9f9ea6d9-4823-44eb-8d1a-d20dd5e4ae1f","total_cost_usd":0.511797,"usage":{"input_tokens":21,"cache_creation_input_tokens":25878,"cache_read_input_tokens":496359,"output_tokens":4071,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25878,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":4071,"cacheReadInputTokens":496359,"cacheCreationInputTokens":25878,"webSearchRequests":0,"costUSD":0.511797,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"136a874d-039d-4481-b043-792d211335bc"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 2m4s

## Merge Queue Failure
- Summary: Added level 35 "Summit" to src/systems/levels.nim — a 3-character stack challenge requiring Bruno (base) + Luca (middle) + Pip (top with double-jump) to reach a high platform exit. Three exits at different heights force ordered disassembly. Updated allLevels array size from 34 to 35 and fixed the corresponding test assertion.\n- Failed gate: make test\n
### Merge Output
```text
Merge made by the 'ort' strategy.
 src/game.nim             |  24 ++++++-
 src/systems/audio.nim    |   2 +-
 src/systems/renderer.nim | 169 ++++++++++++++++++++++++++++++++++++++++++++++-
 src/systems/ui.nim       |  85 +++++++++++++++++++++++-
 tests/test_game.nim      |  32 +++++++++
 5 files changed, 304 insertions(+), 8 deletions(-)
```

### Quality Check Output
```text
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
  [OK] defaultSave returns expected defaults
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip all fields
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] saveVsync persists vsync preference
  [OK] saveWindowPreset persists window preset
  [OK] migration from old save without windowPreset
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
make: *** [test] Error 1
```

## Metrics
- wall_time_seconds: 2137
- coding_wall_seconds: 120
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: test_failure
- model: claude-opus-4-6
- stdout_bytes: 190906

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was hard with 1 attempt(s) in 35m37s.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file level data definition following existing patterns, but the allLevels array size and test assertion coordination with concurrent tickets (0112 and others modifying levels.nim) creates merge/integration risk likely requiring a second attempt after merge queue failure.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 2\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0115/attempt-02.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0115/attempt-02.last_message.txt\n
### Agent Last Message
```text
Done. Added level 35 "Summit" to `src/systems/levels.nim` with:

- 3-character stack: Bruno (base) + Luca (middle) + Pip (top, double-jumps to high platform)
- Pip exit at y:215 (high platform, only reachable via full stack + double-jump)
- Luca exit at y:340 (mid platform)
- Bruno exit at ground level on far side
- Gap with spikes and a wall preventing shortcuts
- Star challenge with 75s time target
- Updated `allLevels` array to 35 and fixed test assertions

All tests pass. PR submitted to merge queue.
```

### Agent Stdout Tail
```text
 (base) + Luca (middle) + Pip (top, double-jumps to high platform)\n- Pip exit at y:215 (high platform, only reachable via full stack + double-jump)\n- Luca exit at y:340 (mid platform)\n- Bruno exit at ground level on far side\n- Gap with spikes and a wall preventing shortcuts\n- Star challenge with 75s time target\n- Updated `allLevels` array to 35 and fixed test assertions\n\nAll tests pass. PR submitted to merge queue.","stop_reason":"end_turn","session_id":"e38661b7-2813-4281-a3cd-d57fee0a0988","total_cost_usd":0.46860625,"usage":{"input_tokens":19,"cache_creation_input_tokens":24665,"cache_read_input_tokens":403010,"output_tokens":4514,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":24665,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":19,"outputTokens":4514,"cacheReadInputTokens":403010,"cacheCreationInputTokens":24665,"webSearchRequests":0,"costUSD":0.46860625,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"e9c4db7f-610c-4f0b-830d-cd711f872cfb"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m11s

**Review Reasoning:** Reviewing the diff against ticket requirements:

**Characters & narration:** `@["pip", "luca", "bruno"]` ✓, narration exact match ✓

**Exit heights:**
- Pip: `Exit(y: 165, height: 50)` → bottom at y:215, matches high platform at y:215 ✓
- Luca: `Exit(y: 290, height: 50)` → bottom at y:340, matches mid platform at y:340 ✓
- Bruno: `Exit(y: 410, height: 50)` → bottom at y:460, ground level on far side (x:900) ✓

**Puzzle constraints:**
- Left wall at x:300, height:360 blocks shortcut to high platform ✓
- Gap spikes at x:250-350 and x:450-550 force stack formation on the stack platform ✓
- Stack platform at x:350-450, y:460 — central position where Bruno+Luca+Pip must assemble ✓

**Star challenge:** `timeTarget: 75.0` ✓, `secretX: 680, secretY: 190` on high platform ✓

**Level number:** Added as level35 (not 34) — correct per ticket's "avoid coupling, append after current last level" instruction, since level34 was already added by ticket 0112 ✓

**Test updates:** `allLevels.len == 35` and `g.currentLevel = 34` both correct ✓

All requirements satisfied and tests pass.
Approved. The implementation correctly fulfills all ticket requirements: 3-character stack puzzle with exits at three distinct heights forcing ordered disassembly, wall and spike hazards preventing shortcuts, exact narration text, 75s star challenge, and proper array/test updates.

## Merge Queue Success
- Summary: Added level 35 "Summit" to src/systems/levels.nim — a 3-character stack challenge requiring Bruno (base) + Luca (middle) + Pip (top with double-jump) to reach a high platform exit. Three exits at different heights (y:215 for Pip, y:340 for Luca, ground for Bruno) force ordered disassembly. Updated allLevels array size to 35 and fixed test assertions in test_level.nim and test_game.nim. All tests pass.\n
### Quality Check Output
```text
Suite] character stacking and riding
  [OK] rider follows base character horizontally
  [OK] three-character stack moves together
  [OK] jumping clears riding relationship
  [OK] side-by-side characters do not ride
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
  [OK] migration from old save without windowPreset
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
- wall_time_seconds: 690
- coding_wall_seconds: 584
- test_wall_seconds: 10
- attempt_count: 2
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 234345

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was hard with 2 attempt(s) in 11m30s.
