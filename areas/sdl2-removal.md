# Area A — SDL2 Removal

**Goal:** Zero SDL2 dependency. Pure treeform stack + native macOS APIs.

**Priority:** Critical — was the #1 blocker. Now complete.

**Status:** All tickets complete. SDL2 has been fully removed from the project.

---

## Current State

SDL2 has been completely removed from the codebase. No `import sdl2` exists anywhere in `src/`.

| File | Previous SDL2 Usage | Replacement |
|------|-------------------|-------------|
| `src/systems/audio.nim` (469 lines) | `sdl2/audio` callback | macOS AudioQueue (AudioToolbox) via Nim FFI. CoreAudio backend with `AudioQueueNewOutput`, buffer allocation, callback-driven PCM. `-d:withAudio` flag preserved. |
| `src/systems/gamepad.nim` | `sdl2/gamecontroller`, `sdl2/joystick` | IOKit HID Manager via Nim FFI. `IOHIDManager` with device matching, connect/disconnect callbacks, input value callbacks. Deadzone and `applyControllerSnapshot()` preserved. |
| `src/systems/input.nim` | `sdl2` SCANCODE constants | Windy `ButtonKey` equivalents (`KeyLeft`, `KeyRight`, `KeyA`, `KeyD`, `KeySpace`). SDL2 event pump replaced by Windy callbacks. |
| `src/together.nim` | `import sdl2`, `sdl2.init()` | Removed. Windy handles windowing, CoreAudio handles audio, IOKit handles gamepad. |
| `together.nimble` | `requires "sdl2 >= 2.0.0"` | Removed. |

The audio system now has per-act tonal palettes (`TonalPalette` type), crossfading between palettes, and UI sound effects (hover, select, back, transition swoosh) — all built on the CoreAudio backend.

---

## Tickets (All Complete)

### A-01 · CoreAudio audio backend `[critical]` — COMPLETE

Replaced SDL2 audio callback with macOS AudioQueue (AudioToolbox framework) via Nim `{.importc.}` / `{.header.}` FFI. Procedural sine wave synthesis, envelope shaping, and 16-voice mixer preserved. `-d:withAudio` compile flag maintained. `playSound()`, `startMusic()`, `stopMusic()` work identically through CoreAudio.

**Files:** `src/systems/audio.nim`

---

### A-02 · IOKit gamepad backend `[critical]` — COMPLETE

Replaced SDL2 game controller with IOKit HID Manager via Nim FFI. Button/axis mapping, 8000-unit deadzone, d-pad/stick separation, and `applyControllerSnapshot()` test interface preserved. Hot-plug connect/disconnect callbacks working.

**Files:** `src/systems/gamepad.nim`

---

### A-03 · Replace SDL2 scancodes in input `[critical]` — COMPLETE

Replaced SDL2 `SCANCODE_*` constants with Windy `ButtonKey` equivalents. Removed `handleInput()` SDL2 event pump — Windy's callback model handles all keyboard input. `import sdl2` removed from input.nim.

**Files:** `src/systems/input.nim`

---

### A-04 · Purge SDL2 from project `[critical]` — COMPLETE

**Depended on:** A-01, A-02, A-03

Removed `import sdl2` and `sdl2.init()` from `together.nim`. Removed `requires "sdl2"` from `together.nimble`. Zero SDL2 references remain in the project. Build verified: `nim c -d:release -d:withAudio src/together.nim`.

**Files:** `src/together.nim`, `together.nimble`

---

## Dependency Graph

```
A-01 (CoreAudio)  ──┐
A-02 (IOKit)      ──┼── A-04 (Purge SDL2)
A-03 (Scancodes)  ──┘
```

All complete.

## Cross-Area Dependencies

- **D-01** (UI sound effects) and **D-02** (per-act tonal palettes) depended on A-01. Both are now unblocked.
- **G-02** (harmonic proximity audio) depended on A-01. Now unblocked.

## Technical Notes

- AudioToolbox and IOKit are macOS system frameworks — no external dependencies.
- Nim FFI via `{.importc.}`, `{.header.}`, and `{.passL.}` used for macOS framework bindings.
- The `-d:withAudio` flag continues to work for CI/test builds that run headless.
- `applyControllerSnapshot()` preserved in gamepad.nim as the test seam.
