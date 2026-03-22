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
