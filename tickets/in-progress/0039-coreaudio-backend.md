# CoreAudio audio backend (replace SDL2 audio)

**Area:** sdl2-removal

Replace the SDL2 audio callback in `src/systems/audio.nim` with macOS AudioToolbox (AudioQueue) via Nim FFI.

## Background

`src/systems/audio.nim` currently wraps its entire audio engine in `when defined(withAudio): import sdl2; import sdl2/audio`. The synthesis, mixer, and envelope code are pure Nim — only the callback registration and buffer management use SDL2 APIs.

## What to do

- Replace `sdl2/audio` imports with `{.header: "<AudioToolbox/AudioToolbox.h>".}` FFI bindings
- Declare the minimal AudioToolbox types and procs needed:
  - `AudioQueueRef`, `AudioQueueBufferRef`, `AudioStreamBasicDescription`
  - `AudioQueueNewOutput`, `AudioQueueAllocateBuffer`, `AudioQueueStart`, `AudioQueueStop`, `AudioQueueDispose`
  - `kAudioFormatLinearPCM`, `kLinearPCMFormatFlagIsSignedInteger`, `kLinearPCMFormatFlagIsPacked`
- The AudioQueue output callback signature is `proc(inUserData: pointer, inAQ: AudioQueueRef, inBuffer: AudioQueueBufferRef) {.cdecl.}` — map the existing `audioCallback` logic to this signature
- Use `AudioQueueAllocateBuffer` for 2-3 pre-allocated buffers (triple-buffering to avoid stutter); re-enqueue each buffer from inside the callback
- Keep all synthesis, mixer, envelope, and `SoundKind` code unchanged
- Maintain `-d:withAudio` guard: `when defined(withAudio)` wraps CoreAudio code; else silent stubs
- Link AudioToolbox: add `{.passL: "-framework AudioToolbox".}` pragma
- Remove the `sdl2.getError()` call in the init error path; use `OSStatus` return code instead

## Files

`src/systems/audio.nim`

## Testing

- Build with `nim c -d:release -d:withAudio src/together.nim` — verify it compiles and links
- Run with audio: ambient music plays on startup; jump/land/death sounds fire
- Build without flag: `nim c -d:release src/together.nim` — compiles silently without audio
- `make test` must still pass (tests compile without `-d:withAudio`)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0039-coreaudio-backend

## Prediction
- predicted_difficulty: hard
- predicted_duration_minutes: 30
- reasoning: Single-file change but requires precise Nim FFI bindings for AudioToolbox C types, correct AudioQueue triple-buffer management, and callback threading — likely needs 2 attempts to get buffer re-enqueueing and type declarations right.
