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
