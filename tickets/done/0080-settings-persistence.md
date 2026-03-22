# Settings persistence and startup application

**Area:** settings-resolution
**Depends:** 0079

Persist settings (window size, fullscreen, VSync) across sessions and apply them on startup. Also migrate the save system from `json` to `jsony` (per AGENTS.md).

## What exists

`src/systems/save.nim` uses `import json` (stdlib) and persists only `fullscreen: bool`. AGENTS.md specifies `jsony` for JSON serialization. `src/together.nim` loads `fullscreen` on startup and applies it.

## What to do

**Migrate `src/systems/save.nim` from `json` to `jsony`:**
- Replace `import json` with `import jsony`.
- Rewrite `writeSave()` to use `toJson(data)` and `loadSave()` to use `fromJson(readFile(path), SaveData)`.
- jsony uses Nim defaults for missing fields, so existing save files (`{"fullscreen": true}`) load correctly into the expanded `SaveData` with zero-value new fields.

**Extend `SaveData`:**
```nim
SaveData* = object
  fullscreen*: bool
  windowPreset*: int   # index into WindowPresets (default 1 = 1120×700)
  vsync*: bool         # default true
```

**Migration check in `loadSave()`:** if `windowPreset == 0` and `fullscreen == false` (both zero — likely a migrated old save), keep `windowPreset = 1` (default 1120×700). Distinguish from a real "preset 0 chosen" case: if the file doesn't exist at all, use defaults.

**On settings change (in `src/together.nim` event handlers for the settings screen):** call `writeSave(currentSaveData)` immediately after applying any setting.

**Startup application in `src/together.nim` `main()`:**
```nim
let save = loadSave()
# Apply window preset
let preset = WindowPresets[clamp(save.windowPreset, 0, WindowPresets.len - 1)]
window.size = ivec2(preset.w, preset.h) * window.contentScale  # scaled
# Monitor fallback: if saved size exceeds current screen, fall back to preset 1
let screen = window.primaryScreenSize()
if window.size.x > screen.x or window.size.y > screen.y:
  window.size = window.defaultWindowSize()
# Apply VSync (already set to true via newWindow vsync param; disable if needed)
if not save.vsync:
  # Disable vsync via OpenGL (platform-specific; no-op if unsupported)
  discard  # implement platform-specific call if Windy doesn't expose it
```

**Files:** `src/systems/save.nim`, `src/together.nim`

## Testing

Change window size and fullscreen settings in the settings screen, quit, restart — verify settings are preserved. Delete save file, restart — verify defaults (1120×700, no fullscreen, VSync on). Old save file with only `fullscreen` field — verify it loads correctly. `make test` passes (update save tests to use jsony).

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0080-settings-persistence

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 17
- reasoning: Two-file change with json→jsony migration, SaveData extension, migration logic, and startup application; well-specified with code snippets but moderate integration risk around window sizing fallback and VSync platform calls.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0080-settings-persistence/.scriptorium/logs/0080/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0080-settings-persistence/.scriptorium/logs/0080/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Here's what was implemented:

- **`src/systems/save.nim`**: Added `windowPreset: int` to `SaveData`, `defaultSave()` returns preset 1 (1120x700), migration in `loadSave()` upgrades old saves missing the field, added `saveWindowPreset()` proc.
- **`src/together.nim`**: Startup applies the saved window preset (with `clamp` and screen-size fallback), settings screen saves `windowPreset` immediately on change, `g.settingsWindowPreset` is set from the saved value.
- **`tests/test_save.nim`**: Updated with tests for defaults, round-trip, migration from old saves, and individual save procs.

All 11 save tests and the full test suite pass.
```

### Agent Stdout Tail
```text
 `saveWindowPreset()` proc.\n- **`src/together.nim`**: Startup applies the saved window preset (with `clamp` and screen-size fallback), settings screen saves `windowPreset` immediately on change, `g.settingsWindowPreset` is set from the saved value.\n- **`tests/test_save.nim`**: Updated with tests for defaults, round-trip, migration from old saves, and individual save procs.\n\nAll 11 save tests and the full test suite pass.","stop_reason":"end_turn","session_id":"4cd35dc7-59f1-4995-ac05-37074338056f","total_cost_usd":0.7156715,"usage":{"input_tokens":18,"cache_creation_input_tokens":36676,"cache_read_input_tokens":489663,"output_tokens":9661,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":36676,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":18,"outputTokens":9661,"cacheReadInputTokens":489663,"cacheCreationInputTokens":36676,"webSearchRequests":0,"costUSD":0.7156715,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"2eb283ad-35fb-44de-8b00-41c5ca89d098"}
```

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Two-file change with json→jsony migration, SaveData extension, migration logic for old saves, and startup window-size application; well-specified with code snippets but moderate integration risk around window sizing fallback and platform-specific VSync handling.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0080-settings-persistence/.scriptorium/logs/0080/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0080-settings-persistence/.scriptorium/logs/0080/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. Changes submitted for merge:

- **`src/systems/save.nim`**: Added `windowPreset: int` to `SaveData`, `saveWindowPreset()` proc, and migration logic in `loadSave()` that detects old saves (missing new fields) and applies sane defaults (preset 1, vsync on).
- **`src/together.nim`**: Startup applies saved window preset (clamped, with screen-size fallback), sets `g.settingsWindowPreset` from saved data, and calls `saveWindowPreset()` immediately on settings change.
- **`tests/test_save.nim`**: 10 tests covering defaults, round-trip, individual save procs, old-save migration, and corrupted file handling.
```

### Agent Stdout Tail
```text
w fields) and applies sane defaults (preset 1, vsync on).\n- **`src/together.nim`**: Startup applies saved window preset (clamped, with screen-size fallback), sets `g.settingsWindowPreset` from saved data, and calls `saveWindowPreset()` immediately on settings change.\n- **`tests/test_save.nim`**: 10 tests covering defaults, round-trip, individual save procs, old-save migration, and corrupted file handling.","stop_reason":"end_turn","session_id":"de9a01c4-385b-4c2d-9883-a90ecdf0494f","total_cost_usd":0.6366089999999999,"usage":{"input_tokens":21,"cache_creation_input_tokens":34786,"cache_read_input_tokens":488233,"output_tokens":6999,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":34786,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":21,"outputTokens":6999,"cacheReadInputTokens":488233,"cacheCreationInputTokens":34786,"webSearchRequests":0,"costUSD":0.6366089999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"5cc78a7f-8fd5-4df2-9de4-158b6553ba03"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m3s

## Merge Queue Success
- Summary: Added windowPreset to SaveData with migration logic for old saves, save on settings change, and startup application with screen-size fallback. Updated tests for defaults, round-trip, migration, and individual save procs. All tests pass.\n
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
- wall_time_seconds: 753
- coding_wall_seconds: 170
- test_wall_seconds: 11
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 222897

## Post-Analysis
- actual_difficulty: easy
- prediction_accuracy: overestimated
- brief_summary: Predicted medium, actual was easy with 1 attempt(s) in 12m33s.
