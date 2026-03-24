---
id: "0163"
title: "Footstep sounds"
filename: "0163-footstep-sounds.md"
area: audio-gameplay
priority: low
---

**Area:** audio-gameplay

**Context:** Characters moving on the ground produce no sound. Subtle footsteps add rhythm and weight — they should be subliminal rather than prominent.

**What to do:**

1. Add `footstepTimer: float` field to the character type in `src/entities/character.nim`.

2. Add `soundFootstep` to `SoundKind` with character-based synthesis parameters:
   | Character | Freq | Duration | Amplitude |
   |-----------|------|----------|-----------|
   | Bruno | 120 Hz | 15 ms | 0.06 |
   | Pip | 400 Hz | 10 ms | 0.03 |
   | Cara | 350 Hz | 8 ms | 0.04 |
   | Luca / Felix / Ivy | 200–280 Hz | 12 ms | 0.04 |

3. Define footstep constants in `src/constants.nim`:
   ```nim
   const
     FootstepMinInterval = 0.20   # seconds between steps at full speed
     FootstepMaxInterval = 0.30   # seconds between steps at low speed
     FootstepSpeedThreshold = 50.0  # px/s minimum to produce sound

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0163-audio-gameplay

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Well-specified addition to 3-4 files following the established SoundKind synthesis pattern — timer field, constants, enum variant, and game loop wiring are all straightforward with exact parameter values provided.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0163/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0163/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented across 5 files:

- **`src/entities/character.nim`** — Added `footstepTimer: float` field and initialization
- **`src/constants.nim`** — Added `FootstepMinInterval` (0.20s), `FootstepMaxInterval` (0.30s), `FootstepSpeedThreshold` (50 px/s)
- **`src/systems/audio.nim`** — Added `soundFootstep` to `SoundKind` and `playFootstepSound` proc with per-character synthesis: Bruno 120Hz/15ms/0.06, Pip 400Hz/10ms/0.03, Cara 350Hz/8ms/0.04, Luca 200Hz/Felix 250Hz/Ivy 280Hz at 12ms/0.04
- **`src/game.nim`** — Wired footstep logic: counts down timer while grounded and moving above threshold, interval scales with speed
- **`tests/test_audio.nim`** — Updated enum count and added `playFootstepSound` safety test
```

### Agent Stdout Tail
```text
nd` and `playFootstepSound` proc with per-character synthesis: Bruno 120Hz/15ms/0.06, Pip 400Hz/10ms/0.03, Cara 350Hz/8ms/0.04, Luca 200Hz/Felix 250Hz/Ivy 280Hz at 12ms/0.04\n- **`src/game.nim`** — Wired footstep logic: counts down timer while grounded and moving above threshold, interval scales with speed\n- **`tests/test_audio.nim`** — Updated enum count and added `playFootstepSound` safety test","stop_reason":"end_turn","session_id":"3d8b8568-e946-4031-b9bb-07c5d8ac6026","total_cost_usd":1.3747284999999994,"usage":{"input_tokens":3574,"cache_creation_input_tokens":52030,"cache_read_input_tokens":1645442,"output_tokens":8358,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":52030,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":3574,"outputTokens":8358,"cacheReadInputTokens":1645442,"cacheCreationInputTokens":52030,"webSearchRequests":0,"costUSD":1.3747284999999994,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8b24efb2-1e6a-4094-b9e5-faed8eead9c8"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m23s

**Review Reasoning:** Let me review the diff carefully against the ticket requirements.
The implementation covers all three ticket requirements cleanly:

**Requirement 1 — `footstepTimer: float` field:** ✅ Added to `Character` type and initialized to `0.0` in `newCharacter`.

**Requirement 2 — `soundFootstep` with per-character synthesis:** ✅ All six characters match the spec exactly:
- Bruno: 120Hz / 15ms / 0.06 ✅
- Pip: 400Hz / 10ms / 0.03 ✅
- Cara: 350Hz / 8ms / 0.04 ✅
- Luca: 200Hz, Felix: 250Hz, Ivy: 280Hz — all 12ms / 0.04 ✅

**Requirement 3 — constants:** ✅ `FootstepMinInterval = 0.20`, `FootstepMaxInterval = 0.30`, `FootstepSpeedThreshold = 50.0` — exact matches.

**Game loop wiring:** The timer countdown, speed-based interval scaling (`FootstepMaxInterval - range * speedT`), and reset-to-zero on air/idle are all correct. The formula is equivalent to the ticket's `0.3 - 0.1 * (speed/maxSpeed)` but properly accounts for the speed threshold floor.

**Tests:** Fixed a pre-existing count mismatch (19→22 by also including `soundSuperBounce` and `soundActTransition` that were missing), and added a safety test for all character IDs.

The area context note about "only the active character's footsteps play" is design guidance not reflected in the ticket requirements — and since non-active characters are typically stationary, it's low-risk in practice.
Approved. All three ticket requirements are correctly implemented across the five touched files, the synthesis parameters match the spec exactly, and the tests are updated appropriately.

## Merge Queue Failure
- Summary: Add footstep sounds: footstepTimer field on Character, FootstepMinInterval/MaxInterval/SpeedThreshold constants, soundFootstep enum variant with per-character synthesis (Bruno 120Hz, Pip 400Hz, Cara 350Hz, Luca/Felix/Ivy 200-280Hz), and game loop wiring that triggers subliminal ticks when grounded and moving above threshold speed.\n
### Merge Output
```text
Auto-merging src/constants.nim
Auto-merging src/entities/character.nim
CONFLICT (content): Merge conflict in src/entities/character.nim
Auto-merging src/game.nim
Automatic merge failed; fix conflicts and then commit the result.
```

## Metrics
- wall_time_seconds: 750
- coding_wall_seconds: 200
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: merge_conflict
- model: claude-opus-4-6
- stdout_bytes: 497074

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was hard with 1 attempt(s) in 12m30s.

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 12
- reasoning: Fresh re-implementation on updated codebase — same well-specified additive changes to 4-5 files with exact parameter values; the original merge conflict was operational, not a code complexity issue.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0163/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0163/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Implemented across 5 files:

- **`src/entities/character.nim`** — Added `footstepTimer: float` field and `0.0` initialization
- **`src/constants.nim`** — Added `FootstepMinInterval` (0.20s), `FootstepMaxInterval` (0.30s), `FootstepSpeedThreshold` (50 px/s)
- **`src/systems/audio.nim`** — Added `soundFootstep` to `SoundKind` and `playFootstepSound` proc with per-character synthesis matching the spec exactly
- **`src/game.nim`** — Wired footstep logic: timer counts down while grounded and moving above threshold, interval scales with speed, resets to zero when airborne or idle
- **`tests/test_audio.nim`** — Updated enum count (19→22) and added `playFootstepSound` safety test for all character IDs
```

### Agent Stdout Tail
```text
dded `soundFootstep` to `SoundKind` and `playFootstepSound` proc with per-character synthesis matching the spec exactly\n- **`src/game.nim`** — Wired footstep logic: timer counts down while grounded and moving above threshold, interval scales with speed, resets to zero when airborne or idle\n- **`tests/test_audio.nim`** — Updated enum count (19→22) and added `playFootstepSound` safety test for all character IDs","stop_reason":"end_turn","session_id":"93c49624-5321-4fec-bbf2-72ea5da4af66","total_cost_usd":0.97419175,"usage":{"input_tokens":1051,"cache_creation_input_tokens":42187,"cache_read_input_tokens":1020886,"output_tokens":7793,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":42187,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":1051,"outputTokens":7793,"cacheReadInputTokens":1020886,"cacheCreationInputTokens":42187,"webSearchRequests":0,"costUSD":0.97419175,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"6b8b2cf3-9c92-45fd-91f5-bae1341f9dd3"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 34s

**Review Reasoning:** Reviewing the diff against the three ticket requirements:

**Requirement 1 — `footstepTimer: float` field:**
- Added to `Character` type ✅
- Initialized to `0.0` in `newCharacter` ✅

**Requirement 2 — `soundFootstep` with per-character synthesis:**
- `soundFootstep` added to `SoundKind` enum ✅
- `playFootstepSound` proc with exact spec parameters: Bruno 120Hz/15ms/0.06, Pip 400Hz/10ms/0.03, Cara 350Hz/8ms/0.04, Luca 200Hz/Felix 250Hz/Ivy 280Hz all 12ms/0.04 ✅
- Stub for no-audio builds added ✅
- `soundFootstep` case in callback dispatches via `discard` (consistent with `soundActTransition` pattern) ✅

**Requirement 3 — Constants:**
- `FootstepMinInterval = 0.20`, `FootstepMaxInterval = 0.30`, `FootstepSpeedThreshold = 50.0` ✅

**Game loop wiring:**
- Active character only ✅
- Grounded + speed ≥ threshold check ✅
- Speed-proportional interval scaling ✅
- Timer reset to 0.0 when airborne/idle ✅
- Uses `scaledDt` ✅

**Tests:**
- Enum count corrected 19→22 (adds `soundSuperBounce`, `soundActTransition`, `soundFootstep` that were missing) ✅
- Safety test covers all six character IDs ✅

All requirements are cleanly met.
Approved. All three ticket requirements are correctly implemented, synthesis parameters match the spec exactly, and the tests are properly updated.

## Merge Queue Failure
- Summary: Add footstep sounds: footstepTimer field on Character, FootstepMinInterval/MaxInterval/SpeedThreshold constants, soundFootstep enum variant with per-character synthesis (Bruno 120Hz, Pip 400Hz, Cara 350Hz, Luca/Felix/Ivy 200-280Hz), and game loop wiring that triggers subliminal ticks when grounded and moving above threshold speed.\n
### Merge Output
```text
Auto-merging src/constants.nim
Auto-merging src/entities/character.nim
CONFLICT (content): Merge conflict in src/entities/character.nim
Auto-merging src/game.nim
CONFLICT (content): Merge conflict in src/game.nim
Auto-merging src/systems/audio.nim
CONFLICT (content): Merge conflict in src/systems/audio.nim
Automatic merge failed; fix conflicts and then commit the result.
```

## Metrics
- wall_time_seconds: 756
- coding_wall_seconds: 283
- test_wall_seconds: 0
- attempt_count: 1
- outcome: reopened
- failure_reason: merge_conflict
- model: claude-opus-4-6
- stdout_bytes: 443922

## Post-Analysis
- actual_difficulty: hard
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was hard with 1 attempt(s) in 12m36s.

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Code changes are straightforward but two consecutive merge failures with escalating conflicts (1→3 files) in character.nim, game.nim, and audio.nim indicate high integration risk requiring careful alignment with concurrent changes on master.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0163/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0163/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Implemented across 5 files:

- **`src/entities/character.nim`** — Added `footstepTimer: float` field and `0.0` initialization
- **`src/constants.nim`** — Added `FootstepMinInterval` (0.20s), `FootstepMaxInterval` (0.30s), `FootstepSpeedThreshold` (50 px/s)
- **`src/systems/audio.nim`** — Added `soundFootstep` to `SoundKind` and `playFootstepSound` proc with per-character synthesis matching the spec exactly
- **`src/game.nim`** — Wired footstep logic: timer counts down while grounded and moving above threshold, interval scales with speed, resets to zero when airborne or idle
- **`tests/test_audio.nim`** — Updated enum count (19→23) and added `playFootstepSound` safety test for all character IDs
```

### Agent Stdout Tail
```text
 — Added `soundFootstep` to `SoundKind` and `playFootstepSound` proc with per-character synthesis matching the spec exactly\n- **`src/game.nim`** — Wired footstep logic: timer counts down while grounded and moving above threshold, interval scales with speed, resets to zero when airborne or idle\n- **`tests/test_audio.nim`** — Updated enum count (19→23) and added `playFootstepSound` safety test for all character IDs","stop_reason":"end_turn","session_id":"71b514e4-da7c-4518-8a1d-cf8fe8f1fa18","total_cost_usd":0.9452995,"usage":{"input_tokens":27,"cache_creation_input_tokens":42820,"cache_read_input_tokens":1010079,"output_tokens":6900,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":42820,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":27,"outputTokens":6900,"cacheReadInputTokens":1010079,"cacheCreationInputTokens":42820,"webSearchRequests":0,"costUSD":0.9452995,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"8af68d91-151a-440a-9b98-cd56f5b96fc2"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 28s

**Review Reasoning:** All three ticket requirements are correctly implemented:

1. `footstepTimer: float` added to `Character` type and initialized to `0.0` ✅
2. `soundFootstep` added to `SoundKind`, `playFootstepSound` proc with exact spec parameters (Bruno 120Hz/15ms/0.06, Pip 400Hz/10ms/0.03, Cara 350Hz/8ms/0.04, Luca 200Hz/Felix 250Hz/Ivy 280Hz all 12ms/0.04), no-audio stub, and callback dispatch ✅
3. `FootstepMinInterval = 0.20`, `FootstepMaxInterval = 0.30`, `FootstepSpeedThreshold = 50.0` ✅

Game loop wiring is correct — active character only, grounded + speed threshold check, speed-proportional interval scaling, `scaledDt` usage, reset on airborne/idle. Tests updated with corrected enum count (19→23) and safety test for all six character IDs.
Approved.

## Merge Queue Success
- Summary: Add footstep sounds: footstepTimer field on Character, FootstepMinInterval/MaxInterval/SpeedThreshold constants, soundFootstep enum variant with per-character synthesis (Bruno 120Hz/15ms/0.06, Pip 400Hz/10ms/0.03, Cara 350Hz/8ms/0.04, Luca 200Hz/Felix 250Hz/Ivy 280Hz at 12ms/0.04), and game loop wiring that triggers subliminal ticks when the active character is grounded and moving above threshold speed.\n
### Quality Check Output
```text
trigger for non-Pip character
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
- wall_time_seconds: 499
- coding_wall_seconds: 153
- test_wall_seconds: 21
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 440634

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: accurate
- brief_summary: Predicted easy, actual was easy with 1 attempt(s) in 8m19s.
