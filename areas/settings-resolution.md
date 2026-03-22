# Area I — Settings & Resolution

**Goal:** Professional settings experience. Real game feel.

**Priority:** High — now complete. Settings screen and persistence are fully functional.

**Status:** All tickets complete.

---

## Current State

**Settings screen:** Fully implemented in `src/systems/ui.nim` as part of the `settings` game state. Accessible from both main menu and pause menu. Three settings options: Window Size (4 presets), Fullscreen toggle, VSync toggle. Keyboard navigation (up/down to move, left/right to change values, Escape to go back). Mouse hover support.

**Save system:** `src/systems/save.nim` (50 lines) persists all settings:
```nim
SaveData* = object
  fullscreen*: bool
  vsync*: bool
  windowPreset*: int            # 0-3 for size presets
  levelStars*: Table[int, array[3, bool]]
```
- `defaultSave()` returns defaults (no fullscreen, vsync on, preset 1 = 1120x700)
- `loadSave()` deserializes with migration (applies defaults if fields missing)
- `writeSave()` serializes to disk
- Individual savers: `saveFullscreen()`, `saveVsync()`, `saveWindowPreset()`

**Window management:** `src/together.nim` applies settings on startup from save data. Window size presets: 800x500, 1120x700, 1440x900, 1920x1200 (all 8:5 aspect ratio matching canvas). Fullscreen via Windy pseudo-fullscreen on macOS. VSync via OpenGL swap interval.

**Game states:** `settings` state exists in the game state enum. `settingsCursor`, `settingsWindowPreset`, `fullscreenEnabled`, `vsyncEnabled` fields in game state.

---

## Tickets (All Complete)

### I-01 · Settings screen `[high]` — COMPLETE

Settings screen implemented with clean vertical layout: Window Size (cycle through 4 presets), Fullscreen toggle, VSync toggle. Accessible from main menu and pause menu. Keyboard and mouse navigation. Back button returns to previous screen (menu vs pause). Visual style matches existing menu/pause aesthetic.

**Files:** `src/systems/ui.nim`, `src/game.nim`

---

### I-02 · Settings persistence and application `[medium]` — COMPLETE

**Depended on:** I-01

`SaveData` extended with fullscreen, vsync, windowPreset fields. Settings applied on startup from save data. Settings written to disk immediately on change. Migration support for old saves (applies defaults if fields missing via jsony). Window size presets maintain 8:5 aspect ratio.

**Files:** `src/systems/save.nim`, `src/together.nim`

---

## Dependency Graph

```
I-01 (Settings screen) ✓ ── I-02 (Persistence) ✓
```

All complete.

## Cross-Area Dependencies

- **I-02** extends the same `SaveData` type that **H-05** (star challenges) extends. Both add fields; they don't conflict (jsony serializes all fields).
- **I-01** adds Settings to the pause menu, which **B-05** (pause menu, complete) also contains. Both are complete and coordinated.
- The fullscreen toggle logic in `together.nim` is shared between the F11 shortcut and the settings screen.

## Technical Notes

- Windy's `window.size` setter triggers window resize on macOS. The renderer handles resize via `beginFrame()` recalculating canvas scaling. No additional resize handling needed.
- The 4 window size presets (800x500, 1120x700, 1440x900, 1920x1200) all maintain 8:5 aspect ratio.
- jsony handles forward/backward compatibility well: unknown fields ignored, missing fields use defaults.
- Settings screen respects the game's contemplative feel with consistent visual language.
