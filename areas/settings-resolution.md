# Area I — Settings & Resolution

**Goal:** Professional settings experience. Real game feel.

**Priority:** High — a settings screen is expected in any shipped game. Currently there is no way for the player to change resolution, toggle fullscreen, or adjust preferences without restarting.

---

## Current State

**Save system:** `src/systems/save.nim` (32 lines) persists only `fullscreen: bool` using jsony JSON serialization. The `SaveData` type has one field. `loadSave()` reads from `~/.together/save.json`, `writeSave()` writes to it. `saveFullscreen()` is a convenience wrapper.

**Fullscreen:** `src/together.nim` (201 lines) handles fullscreen toggle via F11. On macOS, it uses Windy's pseudo-fullscreen (borderless window matching screen size). On other platforms, it uses Windy's native fullscreen. The current fullscreen state is read from the save file on startup.

**Window:** Created via Windy at 1120×700 default size. OpenGL 4.1 context. VSync enabled. Content scale applied for Retina displays. No runtime window resize presets.

**Game states:** `src/game.nim` has: menu, playing, paused, levelWin, credits, actTitle. No `settings` state.

**UI system:** `src/systems/ui.nim` renders menus with Silky. The main menu has: character cards, hero panel, and "Begin Journey" button. The pause menu has: Resume, Restart, Menu buttons. No settings button in either menu.

**Windowing API:** Windy provides `window.size = ivec2(w, h)` for runtime window resize and `window.fullscreen = true/false` for fullscreen toggle. VSync is controlled via OpenGL `swapInterval`.

---

## Tickets

### I-01 · Settings screen `[high]`

**What to do:**
- Add `settings` to the game state enum in `src/game.nim`
- Add a settings screen accessible from:
  - Main menu: add "Settings" button below "Begin Journey" (or beside it)
  - Pause menu: add "Settings" button between "Restart" and "Return to Menu"
- **Settings screen layout:**
  - Title: "Settings" centered at top
  - Options listed vertically, each row: label (left-aligned) and control (right-aligned)
  - **Window Size:** dropdown/cycle with presets: 800×500, 1120×700, 1440×900, 1920×1200
    - Show current value. Left/Right arrows or A/D to cycle through presets.
    - Apply immediately on selection (Windy `window.size` call)
  - **Fullscreen:** toggle (On/Off)
    - Apply immediately (use existing fullscreen toggle logic from `together.nim`)
  - **VSync:** toggle (On/Off)
    - Apply via OpenGL swap interval: `glSwapInterval(1)` for on, `glSwapInterval(0)` for off
  - **Back button** at bottom: returns to the previous screen (menu or pause)
- **Navigation:**
  - Keyboard: Up/Down to move between options, Left/Right to change values, Escape to go back
  - Gamepad: D-pad up/down, left/right, B to go back
  - Hover highlight on focused option (brighter text or underline)
- **Visual style:** match the existing menu/pause aesthetic. Clean, readable, no clutter. Use the same font rendering and color palette.
- Track `previousState: GameState` so "Back" returns to the correct screen (menu vs pause)

**Files:** `src/systems/ui.nim` (settings screen rendering + input), `src/game.nim` (settings state + transition logic)

**Testing:** Open settings from main menu, verify all options display. Change window size, verify window resizes. Toggle fullscreen, verify toggle works. Press Back, verify return to menu. Open settings from pause, verify return to pause.

---

### I-02 · Settings persistence and application `[medium]`

**Depends on:** I-01

**What to do:**
- Extend `SaveData` in `src/systems/save.nim` with new fields:
  ```nim
  SaveData* = object
    fullscreen*: bool
    windowWidth*: int
    windowHeight*: int
    vsync*: bool
  ```
- **Default values:** `fullscreen = false`, `windowWidth = 1120`, `windowHeight = 700`, `vsync = true`
- **On startup** (in `src/together.nim`):
  - Load save data
  - Apply window size: `window.size = ivec2(savedWidth, savedHeight)`
  - Apply fullscreen: use existing fullscreen logic
  - Apply vsync: set swap interval
  - **Fallback:** if saved resolution exceeds the current monitor's resolution (e.g., external monitor was disconnected), fall back to 1120×700. Check via Windy's screen/monitor size API if available, otherwise catch any resize failure.
- **On settings change** (from I-01):
  - When any setting is changed, immediately write the save file
  - Use `writeSave()` to persist
- **Validation:**
  - Window size presets are hardcoded — no arbitrary sizes. This prevents invalid states.
  - If the save file is missing or corrupted, jsony deserialization returns zero-value defaults. Check for zero width/height and apply defaults.
- **Migration:** existing save files only have `fullscreen: bool`. jsony handles missing fields by using Nim's default values (0 for int, false for bool). Add a post-load check: if `windowWidth == 0`, set to defaults.

**Files:** `src/systems/save.nim`, `src/together.nim`

**Testing:** Change settings, quit, restart — verify settings are preserved. Delete save file, restart — verify defaults apply. Set a large resolution, restart on a smaller monitor — verify fallback to 1120×700.

---

## Dependency Graph

```
I-01 (Settings screen) ── I-02 (Persistence)
```

I-01 is the UI/interaction work. I-02 adds persistence and startup application. Strictly sequential.

## Cross-Area Dependencies

- **I-02** extends the save system that **H-05** (star challenges) also extends. Both add new fields to `SaveData`. They don't conflict — jsony serializes all fields regardless of order. But both tickets should be aware they're modifying the same type.
- **I-01** adds a new button to the pause menu, which **B-05** (pause menu overhaul) also modifies. If B-05 is done first, I-01 adds a fourth button to the styled pause menu. If I-01 is done first, B-05 should include the settings button in its layout.
- The fullscreen toggle in `together.nim` is shared between the F11 key shortcut and the settings screen (I-01). Extract the toggle logic into a shared proc if not already done, to avoid duplication.

## Technical Notes

- Windy's `window.size` setter triggers a window resize on macOS. The renderer in `render_backend.nim` already handles window resize via `beginFrame()` which recalculates canvas scaling based on `window.size`. No additional resize handling is needed.
- VSync control: OpenGL's `wglSwapIntervalEXT` / `glXSwapIntervalEXT` / macOS `CGLSetParameter(kCGLCPSwapInterval)`. Windy may expose this, or it can be set via raw OpenGL calls. Check Windy's API first — if it provides a vsync setter, use that.
- The 4 window size presets (800×500, 1120×700, 1440×900, 1920×1200) all maintain the 8:5 aspect ratio that matches the canvas (800×500). This ensures no letterboxing or pillarboxing.
- jsony (the project's JSON library per AGENTS.md) handles forward/backward compatibility well: unknown fields are ignored on deserialize, missing fields use default values. This makes save file migration painless.
- The settings screen should respect the game's `TIME_SCALE` for any animations (hover highlights, button transitions) to maintain the contemplative feel.
