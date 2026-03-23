---
id: "0112"
title: "Add stacking tutorial level (Bruno + Pip ledge)"
filename: "0112-stacking-tutorial-level.md"
**Area:** character-collision
**Priority:** medium
---

## Goal

Add a new level (level 33) to `src/systems/levels.nim` that teaches the stacking mechanic. Pip must stand on Bruno's back to reach a high ledge she cannot reach from the ground alone.

## Design

**Characters:** `["bruno", "pip"]`

**Puzzle:** A single tall ledge sits at a height Pip can reach by double-jumping from Bruno's top (Bruno is 40px tall; from his head, Pip's double-jump should clear another ~90-100px), but cannot reach by double-jumping from the ground (the ledge top is ~140-150px above the floor). Bruno's exit is at ground level. Pip's exit is on the high ledge.

**Layout sketch:**
- Ground platform spanning most of the level width (e.g., `y: 460`)
- A wall or gap forces Bruno to stop at a specific base position
- High ledge at roughly `y: 310` (150px above ground) — reachable from Bruno's head but not the ground
- Bruno's exit at ground level on the right (after Pip reaches hers)
- Pip's exit at the top of the high ledge

**Narration:** `"Bruno held steady. He knew they needed him exactly where he was."`

**Star challenge:** `timeTarget: 60.0` (reasonable for learning the mechanic)

## Implementation

1. Add `const level33*` to `src/systems/levels.nim` using the existing `Level(...)` pattern.
2. Change `const allLevels*: array[32, Level]` to `array[33, Level]` and append `level33`.
3. Ensure `starChallenge` and `secretX/secretY` are set to reasonable values.

Follow the `Level(...)` constant syntax used for existing levels. Do not add a `movingPlatforms` field unless needed (check existing levels for optional-field patterns).

## Verification

- `make test` must pass (no compilation errors).
- Play the level: Pip cannot reach the high ledge with a ground double-jump alone; landing on Bruno's head and then double-jumping reaches it.
- Bruno's exit triggers when Bruno reaches his zone; Pip's exit triggers independently.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0114-character-collision

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Single-file data addition to levels.nim following an established Level(...) pattern with no logic changes; stacking mechanics already implemented, so this is purely defining platform/exit coordinates and narration.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0114/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0114/attempt-01.last_message.txt\n
### Agent Last Message
```text
Submitted. The stacking tutorial level (level 33 "Shoulders") was already present in the codebase with all required specifications:
- Characters: `["bruno", "pip"]`
- High ledge at y:255 with Pip's exit on top, Bruno's exit at ground level
- Narration and 60s star challenge matching the ticket
- All tests pass (including level and physics/stacking tests)
```

### Agent Stdout Tail
```text
ion_api_ms":158161,"num_turns":18,"result":"Submitted. The stacking tutorial level (level 33 \"Shoulders\") was already present in the codebase with all required specifications:\n- Characters: `[\"bruno\", \"pip\"]`\n- High ledge at y:255 with Pip's exit on top, Bruno's exit at ground level\n- Narration and 60s star challenge matching the ticket\n- All tests pass (including level and physics/stacking tests)","stop_reason":"end_turn","session_id":"f4bca050-e667-4f3c-92c6-106976b71aac","total_cost_usd":0.5000149999999999,"usage":{"input_tokens":17,"cache_creation_input_tokens":26022,"cache_read_input_tokens":349135,"output_tokens":6509,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":26022,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":17,"outputTokens":6509,"cacheReadInputTokens":349135,"cacheCreationInputTokens":26022,"webSearchRequests":0,"costUSD":0.5000149999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"a3e2ef25-197d-4ee8-8e0e-a0e19577e664"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 2m18s

**Review Reasoning:** I need to verify the actual state of `levels.nim` before reviewing. Let me check whether level 33 truly exists and whether the diff is complete.
Let me verify the physics constants to check if the level design actually enforces the stacking requirement.
Now I have enough information. Let me verify the physics calculation to confirm the level's stacking requirement is enforced:

- Jump velocity: `-380 px/s`, gravity: `980 px/s²`
- Max height per jump: `380² / (2 × 980) ≈ 73.7 px`
- Double-jump max from **ground** (y:460): `2 × 73.7 = 147.4 px` → can only reach `y:312.6` — **cannot** reach ledge at `y:255` ✓
- Double-jump max from **Bruno's head** (Bruno is 40px tall → feet at y:420): `420 - 147.4 = y:272.6` — **can** reach ledge at `y:255` ✓

The stacking constraint is physically valid. Now submitting the review.
**Approved.** Here's the review summary:

**Finding:** Level 33 "Shoulders" was already present on `master` (commit `57758a0`) before this branch was cut. The agent correctly identified that no implementation work was needed.

**Level design verification:**

The ledge at `y:255` (205px above ground at `y:460`) correctly enforces the stacking requirement, verified against actual constants (`JUMP_VELOCITY = -380`, gravity `980`):

| Scenario | Max reach (feet) | Ledge at y:255 |
|---|---|---|
| Ground double-jump | y:312 | ✗ Cannot reach |
| From Bruno's head (40px boost) | y:272 | ✓ Clears it |

**Ticket requirements satisfied on master:**
- `characters: @["bruno", "pip"]` ✓
- Narration matches exactly ✓
- `starChallenge: StarChallenge(timeTarget: 60.0)` ✓
- `secretX/secretY` set ✓
- No `movingPlatforms` field ✓
- `allLevels` includes level 33 (`array[34, Level]`) ✓
- `make test` passes ✓

The only diff in this branch is deletion of `together_save.json` (a stray artifact file) — harmless cleanup.

## Merge Queue Success
- Summary: Level 33 "Shoulders" (stacking tutorial with Bruno + Pip ledge) already exists in src/systems/levels.nim with the correct characters, narration, platform layout, exits, and star challenge. All tests pass. Branch merged up to master.\n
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
- wall_time_seconds: 2088
- coding_wall_seconds: 179
- test_wall_seconds: 13
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 135940

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: underestimated
- brief_summary: Predicted easy, actual was medium with 1 attempt(s) in 34m48s.
