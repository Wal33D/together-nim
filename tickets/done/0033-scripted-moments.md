# Implement scripted emotional moments

**Area:** narration
**Depends:** 0023

Add special scripted moments triggered by gameplay events:
1. Level 7 (Bruno introduction): When Bruno first presses a button, all characters do a small celebration bounce (vy = -100 briefly)
2. Level 13 (all 6 together): When the last character reaches their exit, trigger special narration: "Together. Finally, together."
3. Level 19 (Pip alone then reunion): When Pip reaches the other characters, trigger narration: "They were waiting. They had always been waiting."
4. Level 30 (finale): When all characters enter the single exit, hold for 2 seconds with screen slowly brightening before transitioning to credits
5. Implement as a `checkScriptedMoments(game, level)` proc called after physics each frame
6. Track which moments have triggered to avoid repeats (`triggeredMoments: set[int]`)

## Acceptance criteria
- At least 4 scripted moments trigger correctly
- Moments enhance emotional experience
- Don't re-trigger on replay
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0033-scripted-moments

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Cross-module implementation touching game state (triggeredMoments set), a new scripted moments module, main loop integration, and narration/rendering systems, with 4+ distinct event-detection conditions and a timed screen-brightening effect for level 30 — likely needs 2 attempts due to integration complexity across physics, narration, and rendering.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0033-scripted-moments/.scriptorium/logs/0033/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0033-scripted-moments/.scriptorium/logs/0033/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's a summary of what was implemented:

**Changes across 3 files (+334 lines):**

- **`src/game.nim`** — Added `triggeredMoments: set[uint8]`, `finaleTimer`, `finaleActive`, and `screenBrightness` fields to `Game`. Added `checkScriptedMoments` proc with 4 moments:
  - **Level 7**: Button activation edge → all grounded characters get `vy = -100` celebration bounce
  - **Level 13**: All characters at exits → narration "Together. Finally, together."
  - **Level 19**: Pip within 80px of another character → narration "They were waiting. They had always been waiting."
  - **Level 30**: All at exits → 2-second screen brightening then credits (bypasses normal win)
  
  Integrated into update loop after physics/before win check. `startGame` clears moments; `loadLevel` resets finale state.

- **`src/systems/renderer.nim`** — Added white screen brightening overlay driven by `game.screenBrightness` for the level 30 finale.

- **`tests/test_scripted_moments.nim`** — 10 tests covering all 4 moments, re-trigger prevention, airborne exclusion, negative cases, and state resets.
```

### Agent Stdout Tail
```text
d into update loop after physics/before win check. `startGame` clears moments; `loadLevel` resets finale state.\n\n- **`src/systems/renderer.nim`** — Added white screen brightening overlay driven by `game.screenBrightness` for the level 30 finale.\n\n- **`tests/test_scripted_moments.nim`** — 10 tests covering all 4 moments, re-trigger prevention, airborne exclusion, negative cases, and state resets.","stop_reason":"end_turn","session_id":"88dea3e3-e318-4853-993c-073d4988a738","total_cost_usd":1.9680837499999997,"usage":{"input_tokens":26,"cache_creation_input_tokens":87771,"cache_read_input_tokens":1511670,"output_tokens":26542,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":87771,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":26,"outputTokens":26542,"cacheReadInputTokens":1511670,"cacheCreationInputTokens":87771,"webSearchRequests":0,"costUSD":1.9680837499999997,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"479af740-d6eb-46c0-bf40-476f52d2c1d6"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 42s

## Merge Queue Success
- Summary: Implement scripted emotional moments system with 4 gameplay-triggered events: Level 7 celebration bounce on Bruno's button press, Level 13 special narration when all 6 reach exits, Level 19 reunion narration when Pip reaches others, Level 30 finale with 2-second screen brightening before credits. Moments tracked via set[uint8] to prevent re-triggers. 10 new tests, all 154 tests pass.\n
### Quality Check Output
```text
OK] character in another character's exit is not marked
  [OK] character not in exit zone is not marked

[Suite] button/door mechanics
  [OK] grounded character on button opens matching door
  [OK] heavy button only responds to Bruno
  [OK] Bruno can press heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
  [OK] multi-waypoint platform traverses segments

[Suite] dying character physics
  [OK] dying character skips gravity
  [OK] dying character is invulnerable to hazards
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
- wall_time_seconds: 560
- coding_wall_seconds: 486
- test_wall_seconds: 10
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 577718

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted hard, actual was easy with 1 attempt(s) in 9m20s.
