# Area A — SDL2 Removal

**Goal:** Zero SDL2 dependency. Pure treeform stack + native macOS APIs.

**Priority:** Critical — blocks audio evolution (D-01, D-02) and is a prerequisite for the final purge.

---

## Current State

SDL2 is imported in exactly 4 source files and 1 test file:

| File | SDL2 Usage | Lines |
|------|-----------|-------|
| `src/systems/audio.nim` | `sdl2/audio` — raw audio callback for procedural sine wave synthesis. 16-voice mixer, envelope shaping, two-layer music bed. Conditional on `-d:withAudio`. | 276 |
| `src/systems/gamepad.nim` | `sdl2`, `sdl2/gamecontroller`, `sdl2/joystick` — controller lifecycle, button/axis mapping, 8000-unit deadzone, d-pad vs stick tracking. | 233 |
| `src/systems/input.nim` | `sdl2` — imports only for `SCANCODE_*` constants (LEFT=80, RIGHT=79, A=4, D=7, SPACE=44, etc.). Maps scancodes to game actions via `processKey()` and `handleInput()`. | 56 |
| `src/together.nim` | `import sdl2` — initialization call. Windy already handles windowing; SDL2 is only needed here because audio.nim and gamepad.nim depend on it. | — |
| `tests/test_gamepad.nim` | Imports `sdl2/gamecontroller` for test scaffolding. | — |

The `together.nimble` file lists `requires "sdl2 >= 2.0.0"`.

Everything else (Windy, Boxy, Silky, Pixie) is already SDL2-free.

---

## Tickets

### A-01 · CoreAudio audio backend `[critical]`

Replace SDL2 audio callback with macOS AudioQueue (AudioToolbox framework) via Nim `{.importc.}` / `{.header.}` FFI.

**What exists:** `src/systems/audio.nim` (276 lines) has a complete procedural audio engine:
- `audioCallback(userdata, stream, len)` fills a PCM buffer via SDL2's callback model
- SAMPLE_RATE=44100, BUFFER_SAMPLES=512, MAX_INSTANCES=16
- `SoundKind` enum for all sound effects
- Two-layer ambient music bed (lower pulse + brighter companion)
- 5ms fade-to-avoid-pops system
- Envelope types: flat, decay

**What to do:**
- Replace `sdl2/audio` imports with AudioToolbox `{.header: "<AudioToolbox/AudioToolbox.h>".}` FFI
- Use `AudioQueueNewOutput` + `AudioQueueAllocateBuffer` + `AudioQueueStart` to replicate the callback model
- The AudioQueue callback signature (`proc(inUserData: pointer, inAQ: AudioQueueRef, inBuffer: AudioQueueBufferRef)`) maps cleanly to the existing `audioCallback`
- Keep all synthesis, mixer, and envelope code unchanged
- Maintain `-d:withAudio` conditional: `when defined(withAudio)` wraps CoreAudio, else silent stubs
- Link with `-framework AudioToolbox` via `{.passL.}` pragma
- Deliverable: `playSound()`, `startMusic()`, `stopMusic()` work identically

**Files:** `src/systems/audio.nim`

**Testing:** Build with `nim c -d:release -d:withAudio src/together.nim`. Verify ambient music plays and sound effects trigger on jump/land/death. Build without `-d:withAudio` and verify silent compilation.

---

### A-02 · IOKit gamepad backend `[critical]`

Replace SDL2 game controller with IOKit HID Manager via Nim FFI.

**What exists:** `src/systems/gamepad.nim` (233 lines):
- `controller: GameControllerPtr` global state
- `openFirstController()` / `closeController()` lifecycle
- `handleControllerButton(game, button, isDown)` maps buttons to game actions
- A=jump/confirm, B=restart, Start=pause, LB/RB=character switch
- D-pad vs analog stick input separation (prevents fighting)
- `AXIS_DEADZONE = 8000'i16`
- `applyControllerSnapshot()` test interface

**What to do:**
- Import IOKit HID: `{.header: "<IOKit/hid/IOHIDManager.h>".}` FFI
- Create `IOHIDManager` with `kIOHIDOptionsTypeNone`
- Set device matching for `kHIDUsage_GD_GamePad` and `kHIDUsage_GD_Joystick`
- Register `IOHIDDeviceCallback` for connect/disconnect (maps to `openFirstController`/`closeController`)
- Register `IOHIDValueCallback` for input events
- Map HID usage pages/usages to existing button constants
- Preserve the 8000-unit deadzone, d-pad/stick separation, and `applyControllerSnapshot()` test interface
- Link with `-framework IOKit -framework CoreFoundation` via `{.passL.}` pragma

**Files:** `src/systems/gamepad.nim`, `tests/test_gamepad.nim`

**Testing:** `make test` (gamepad tests). Manual: connect/disconnect controller, verify button mapping, verify deadzone.

---

### A-03 · Replace SDL2 scancodes in input `[critical]`

**What exists:** `src/systems/input.nim` (56 lines) imports `sdl2` only for SCANCODE constants and the `Event` type. It defines `processKey()` and `handleInput()`.

**What to do:**
- The keyboard input path is already dual: Windy handles key events in `together.nim` via `window.onButtonPress` / `window.onButtonRelease`. The SDL2 path in `input.nim` is the legacy route.
- Replace SDL2 `SCANCODE_*` constants with Windy `ButtonKey` equivalents (e.g., `KeyLeft`, `KeyRight`, `KeyA`, `KeyD`, `KeySpace`)
- Rewrite `processKey()` to accept Windy `Button` instead of SDL2 scancode
- Remove `handleInput()` (SDL2 event pump) — Windy's callback model replaces it
- Remove `import sdl2` entirely

**Files:** `src/systems/input.nim`

**Testing:** Build and run. Verify all keyboard controls work: movement (arrows/WASD), jump (space), character switch (1-6), pause (ESC), restart (R).

---

### A-04 · Purge SDL2 from project `[critical]`

**Depends on:** A-01, A-02, A-03

**What to do:**
- Remove `import sdl2` and any `sdl2.init()` / `sdl2.quit()` from `src/together.nim`
- Remove `requires "sdl2 >= 2.0.0"` from `together.nimble`
- Remove any SDL2 references from Makefile if present
- Grep the entire repo for `sdl2` — there should be zero hits
- Verify full build: `nim c -d:release -d:withAudio src/together.nim`
- Verify `make test` passes

**Files:** `src/together.nim`, `together.nimble`, `Makefile`

---

## Dependency Graph

```
A-01 (CoreAudio)  ──┐
A-02 (IOKit)      ──┼── A-04 (Purge SDL2)
A-03 (Scancodes)  ──┘
```

A-01, A-02, A-03 are fully independent and can be worked in parallel.
A-04 is a cleanup gate that depends on all three.

## Cross-Area Dependencies

- **D-01** (UI sound effects) and **D-02** (per-act tonal palettes) depend on A-01 being complete, since they extend the audio system.

## Technical Notes

- AudioToolbox and IOKit are macOS system frameworks — no external dependencies needed.
- Nim FFI via `{.importc.}`, `{.header.}`, and `{.passL.}` is the standard approach for macOS framework bindings.
- The `-d:withAudio` flag must continue to work for CI/test builds that run headless without audio hardware.
- Keep `applyControllerSnapshot()` in gamepad.nim as the test seam — tests should not need a physical controller.
