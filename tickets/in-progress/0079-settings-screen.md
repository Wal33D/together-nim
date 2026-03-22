# Settings screen

**Area:** settings-resolution

Add a settings screen accessible from the main menu and pause menu, with options for window size, fullscreen, and VSync.

## What exists

`src/game.nim` has states: menu, playing, paused, levelWin, credits, actTitle, levelSelect. No `settings` state. `src/systems/ui.nim` renders menus using Silky. `src/together.nim` handles F11 fullscreen toggle via `setFullscreen()` proc. No in-game settings UI exists.

## What to do

**Add `settings` to `GameState` enum in `src/game.nim`.**

**Add to `Game`:**
- `previousState: GameState` — so "Back" returns to the correct screen.
- `settingsCursor: int` — currently focused option (0=WindowSize, 1=Fullscreen, 2=VSync).
- `settingsWindowPreset: int` — index into preset array (0..3).

**Window size presets (add to `src/constants.nim`):**
```nim
WindowPresets*: array[4, tuple[w, h: int]] = [
  (800, 500), (1120, 700), (1440, 900), (1920, 1200)
]
```

**Settings screen rendering in `src/systems/ui.nim`:**
- Full dark background (match pause menu style).
- Title "Settings" centered at top.
- Three option rows, each with label (left) and value/control (right):
  - "Window Size": shows current preset e.g. "1120 × 700", ← → arrows hint.
  - "Fullscreen": "On" / "Off".
  - "VSync": "On" / "Off".
- Highlighted row uses brighter text (alpha 255 vs 180).
- "Back" button at bottom.

**Input handling in `src/together.nim` (`handleKeyboardInput`):**
- In `settings` state: Up/Down move `settingsCursor`, Left/Right change the focused option, Escape triggers Back.
- On window size change: call `window.size = ivec2(preset.w, preset.h)` (scaled by `window.contentScale`).
- On fullscreen toggle: call existing `setFullscreen()` proc.
- On VSync toggle: call OpenGL swap interval. Windy may expose this; if not, use `wglSwapIntervalEXT`/`glXSwapIntervalEXT` directly (only needed on non-macOS builds).

**Entry points:**
- Main menu: add "Settings" option to the menu navigation cycle (after "Begin Journey" or "Level Select").
- Pause menu: add "Settings" as a fourth pause option (after "Return to Menu").

**Files:** `src/game.nim`, `src/systems/ui.nim`, `src/together.nim`, `src/constants.nim`

## Testing

Open settings from main menu: verify all 3 options display. Change window size preset: verify window resizes. Toggle fullscreen: verify it works. Press Back: verify return to menu. Open settings from pause: verify return to pause after Back. Navigate with arrow keys: verify cursor moves correctly. `make test` passes.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0079-settings-screen

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 28
- reasoning: Touches 4 files with new game state, full settings UI rendering, multi-directional input handling, platform-specific VSync control, and integration into both main menu and pause menu navigation cycles — likely needs 2 attempts due to UI/input integration risk.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 3\n- Attempt Count: 3\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0079-settings-screen/.scriptorium/logs/0079/attempt-03.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0079-settings-screen/.scriptorium/logs/0079/attempt-03.last_message.txt\n
### Agent Last Message
```text
d submitted. Here's a summary of the changes:

**6 files changed, 280 insertions(+), 68 deletions(-):**

- **`src/constants.nim`** — Added `WindowPresets` array with 4 size options: 800x500, 1120x700, 1440x900, 1920x1200
- **`src/game.nim`** — Added `settings` to `GameState` enum; added `previousState`, `settingsCursor`, `settingsWindowPreset`, `fullscreenEnabled`, `vsyncEnabled` fields to `Game`; added `openSettings` proc
- **`src/systems/save.nim`** — Added `vsync` field to `SaveData` with persistence via `saveVsync` proc
- **`src/systems/ui.nim`** — Added `renderSettings` proc with 3 option rows + Back button; added 4th "Settings" button to pause modal; added clickable "Settings" link on main menu; added `cycleSettingsCursor` proc; updated pause selection count to 4
- **`src/systems/renderer.nim`** — Added `settings` case that renders appropriate background based on `previousState`
- **`src/together.nim`** — Reordered procs for forward declaration; added `applySettingsChange` for window resize/fullscreen/VSync; added settings state input handling with Up/Down/Left/Right/Escape; Esc on main menu opens settings; synced fullscreen state between save data and game object
```

### Agent Stdout Tail
```text
src/systems/renderer.nim`** — Added `settings` case that renders appropriate background based on `previousState`\n- **`src/together.nim`** — Reordered procs for forward declaration; added `applySettingsChange` for window resize/fullscreen/VSync; added settings state input handling with Up/Down/Left/Right/Escape; Esc on main menu opens settings; synced fullscreen state between save data and game object","stop_reason":"end_turn","session_id":"8eddc347-a9e0-46b0-919c-a8193336dd47","total_cost_usd":4.658354999999999,"usage":{"input_tokens":86,"cache_creation_input_tokens":98960,"cache_read_input_tokens":6420250,"output_tokens":33172,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":98960,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":86,"outputTokens":33172,"cacheReadInputTokens":6420250,"cacheCreationInputTokens":98960,"webSearchRequests":0,"costUSD":4.658354999999999,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"afa37e12-5c9c-4254-940b-2b1e5bc66cc2"}
```
