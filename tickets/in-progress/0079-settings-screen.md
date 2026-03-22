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
