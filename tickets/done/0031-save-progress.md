# Implement save/load game progress

**Area:** core-engine
**Depends:** 0030

Save and load player progress:
1. Save file at `~/.together/save.json` containing:
   - `highestCompletedLevel: int`
   - `totalDeaths: int`
   - `totalPlayTime: float` (seconds)
2. Save automatically when completing a level
3. Load on game startup
4. Create directory if it doesn't exist
5. Use Nim's `json` module for serialization
6. Display stats on credits screen: levels completed, deaths, play time

## Acceptance criteria
- Progress persists between game sessions
- Save file is human-readable JSON
- Corrupted save file doesn't crash the game (fallback to fresh start)
- `make test` passes

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0031-save-progress

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Multi-file integration (new save/load module, level-completion hook, startup loader, credits screen display) with straightforward JSON serialization and file I/O logic; one attempt expected with slight integration risk across 3-4 modules.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0031/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/logs/coder/0031/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **Save file path**: Moved from `together_save.json` (CWD) to `~/.together/save.json`, with auto-created directory
- **New SaveData fields**: `totalDeaths: int` and `totalPlayTime: float`
- **Auto-save on level completion**: Deaths and play time are persisted alongside star progress in a single write
- **Load on startup**: `newGame()` now loads saved deaths, play time, and highest completed level
- **Credits screen stats**: Shows "Levels: X, Deaths: Y, Time: Zm Zs" from the save file
- **Corruption safety**: Existing `try/except CatchableError` falls back to defaults (tested)
- **Tests**: 3 new test cases + updated existing tests for new fields and path; all pass
```

### Agent Stdout Tail
```text
sted alongside star progress in a single write\n- **Load on startup**: `newGame()` now loads saved deaths, play time, and highest completed level\n- **Credits screen stats**: Shows \"Levels: X, Deaths: Y, Time: Zm Zs\" from the save file\n- **Corruption safety**: Existing `try/except CatchableError` falls back to defaults (tested)\n- **Tests**: 3 new test cases + updated existing tests for new fields and path; all pass","stop_reason":"end_turn","session_id":"4a00d74d-c072-41d5-8083-9febfd4649d2","total_cost_usd":1.74327875,"usage":{"input_tokens":47,"cache_creation_input_tokens":54367,"cache_read_input_tokens":2015597,"output_tokens":14448,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":54367,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":48,"outputTokens":14607,"cacheReadInputTokens":2076140,"cacheCreationInputTokens":54367,"webSearchRequests":0,"costUSD":1.74327875,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"ddcd7156-f4e4-4333-8f33-de28eff6574d"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m6s

**Review Reasoning:** ILE = "together_save.json"` to `SaveDirName/.together` + `SaveFileName/save.json`. `save.nim` computes `saveFilePath = getHomeDir() / SaveDirName / SaveFileName` → `~/.together/save.json`. `SaveData` gains `totalDeaths: int` and `totalPlayTime: float`. ✓

**Auto-save on level completion** — `game.nim` level-complete block writes `highestCompletedLevel`, `totalDeaths`, and `totalPlayTime` to disk in a single `writeSave()` call. ✓

**Load on startup** — `newGame()` calls `loadSave()` and seeds `totalDeaths`, `highestCompletedLevel`, and `elapsedTime` from the save. ✓

**Directory creation** — `writeSave()` calls `createDir(saveDir)` before writing. ✓

**JSON serialization** — uses `jsony` (project's standard; AGENTS.md explicitly recommends it over `std/json`). ✓

**Credits screen stats** — `ui.nim` reads the save and renders `"Levels: X    Deaths: Y    Time: Zm Zs"`. Panel height bumped from 340→380 to fit. ✓

**Corruption safety** — existing `try/except CatchableError` in `loadSave()` falls back to `defaultSave()`. Test covers it. ✓

**Tests** — three new test cases (`saveLevelProgress persists`, `updates highest level only when higher`, `writeSave creates directory`) plus field additions to existing tests. Test file now uses exported `saveFilePath` instead of the old `SAVE_FILE` constant. ✓

**Minor observation:** `saveLevelProgress` is defined in `save.nim` but never called — the in-line logic in `game.nim` handles it. Dead code, but harmless. `saveHighestLevel` is similarly orphaned (its call was removed), though that was pre-existing.

Everything required by the ticket is implemented correctly.
Approved. The implementation correctly satisfies all ticket requirements: save file at `~/.together/save.json`, three required fields, auto-save on level completion, load on startup with directory auto-creation, JSON serialization via `jsony`, credits screen stats display, and graceful corruption fallback. Tests are updated and passing.

## Merge Queue Success
- Summary: Implement save/load game progress: save file at ~/.together/save.json with totalDeaths, totalPlayTime, and highestCompletedLevel. Progress auto-saves on level completion and loads on startup. Credits screen displays stats. Directory auto-created. Corrupted saves fall back to defaults. All tests pass.\n
### Quality Check Output
```text
rip fullscreen false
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
  [OK] defaultSave has highestCompletedLevel of -1
  [OK] saveHighestLevel persists level
  [OK] saveHighestLevel only increases
  [OK] migration from old save without highestCompletedLevel
  [OK] saveLevelProgress persists deaths and play time
  [OK] saveLevelProgress updates highest level only when higher
  [OK] writeSave creates directory if missing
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
- wall_time_seconds: 1238
- coding_wall_seconds: 1036
- test_wall_seconds: 2
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 583042

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: accurate
- brief_summary: Predicted medium, actual was medium with 1 attempt(s) in 20m38s.
