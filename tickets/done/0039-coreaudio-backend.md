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

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0039-coreaudio-backend/.scriptorium/logs/0039/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0039-coreaudio-backend/.scriptorium/logs/0039/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The CoreAudio backend is implemented:

- **FFI bindings**: Declared `AudioQueueRef`, `AudioQueueBufferRef`, `AudioStreamBasicDescription`, and the 6 required AudioQueue procs with `{.importc, header.}` pragmas
- **Triple-buffering**: 3 pre-allocated buffers via `AudioQueueAllocateBuffer`, primed during init and re-enqueued in the callback
- **Thread safety**: POSIX `pthread_mutex_t` replaces SDL2's `lockAudio`/`unlockAudio` (avoids `--threads:on` requirement for `std/locks`)
- **Linking**: `{.passL: "-framework AudioToolbox".}` pragma
- **Error handling**: `OSStatus` codes instead of `sdl2.getError()`
- All synthesis/mixer/envelope code unchanged, `-d:withAudio` guard preserved, `make test` passes
```

### Agent Stdout Tail
```text
init and re-enqueued in the callback\n- **Thread safety**: POSIX `pthread_mutex_t` replaces SDL2's `lockAudio`/`unlockAudio` (avoids `--threads:on` requirement for `std/locks`)\n- **Linking**: `{.passL: \"-framework AudioToolbox\".}` pragma\n- **Error handling**: `OSStatus` codes instead of `sdl2.getError()`\n- All synthesis/mixer/envelope code unchanged, `-d:withAudio` guard preserved, `make test` passes","stop_reason":"end_turn","session_id":"2a66ca84-46fc-46e7-a2e9-3b4477bdcc6b","total_cost_usd":1.4163175000000001,"usage":{"input_tokens":18,"cache_creation_input_tokens":58352,"cache_read_input_tokens":682005,"output_tokens":28421,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":58352,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":18,"outputTokens":28421,"cacheReadInputTokens":682005,"cacheCreationInputTokens":58352,"webSearchRequests":0,"costUSD":1.4163175000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"164e3e21-1dca-4160-94f1-b86ce3e22a66"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 1m42s

## Merge Queue Success
- Summary: Replace SDL2 audio backend with macOS CoreAudio AudioQueue. Added minimal AudioToolbox FFI bindings (AudioQueueRef, AudioQueueBufferRef, AudioStreamBasicDescription, and the required AudioQueue procs). The AudioQueue callback uses triple-buffered output with a pthread mutex replacing SDL2's lockAudio/unlockAudio. All synthesis, mixer, envelope, and SoundKind code is unchanged. The -d:withAudio guard is preserved, and OSStatus codes replace sdl2.getError() in error paths.\n
### Quality Check Output
```text
[OK] vertical separation means no intersection

[Suite] gravity
  [OK] vy increases with gravity each frame
  [OK] gravity accumulates over multiple frames
  [OK] vy is clamped to MAX_FALL_SPEED

[Suite] platform collision
  [OK] character lands on platform from above
  [OK] grounded is false when airborne
  [OK] character does not pass through platform floor
  [OK] horizontal movement is blocked by wall platform

[Suite] applyJump
  [OK] jump sets vy to JUMP_VELOCITY when grounded
  [OK] jump does nothing when not grounded

[Suite] hazard collision
  [OK] character touching hazard is marked dead
  [OK] character not touching hazard is not dead

[Suite] exit detection
  [OK] character in their exit zone is marked exited
  [OK] character in another character's exit is not marked
  [OK] character not in exit zone is not marked

[Suite] button/door mechanics
  [OK] grounded character on button opens matching door
  [OK] heavy button only responds to Bruno
  [OK] Bruno can press heavy button
  [OK] door closes when character leaves button
  [OK] closed door blocks character

[Suite] wall jump (Cara)
  [OK] Cara detects wall touch when hitting wall while airborne
  [OK] Cara wall-slide caps vy at 120

[Suite] moving platforms
  [OK] moving platform position updates with time
  [OK] moving platform ping-pongs at end
  [OK] moving platform ping-pongs at start
  [OK] character lands on moving platform
  [OK] character rides moving platform horizontally
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles
--- tests/test_save.nim ---

[Suite] save system
  [OK] defaultSave returns fullscreen false
  [OK] loadSave returns defaults when no file exists
  [OK] writeSave and loadSave round-trip fullscreen true
  [OK] writeSave and loadSave round-trip fullscreen false
  [OK] saveFullscreen persists fullscreen preference
  [OK] loadSave handles corrupted file gracefully

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 1039
- coding_wall_seconds: 484
- test_wall_seconds: 3
- attempt_count: 1
- outcome: done
- failure_reason: 
- model: claude-opus-4-6
- stdout_bytes: 323115

## Post-Analysis
- actual_difficulty: medium
- prediction_accuracy: overestimated
- brief_summary: Predicted hard, actual was medium with 1 attempt(s) in 17m19s.
