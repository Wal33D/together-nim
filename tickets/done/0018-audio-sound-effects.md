# Implement sound effects using SDL2 audio

**Area:** narration

Create `src/systems/audio.nim` using SDL2's built-in audio (no SDL2_mixer dependency — use raw SDL2 audio callbacks to generate sounds procedurally):

1. Initialize SDL2 audio subsystem (INIT_AUDIO already called in together.nim)
2. Create a simple tone generator that produces short sine wave beeps at different frequencies
3. Sound effects to implement:
   - Jump: short rising tone (300hz -> 500hz, 80ms)
   - Land: short low thud (100hz, 50ms, with quick decay)
   - Death: descending tone (400hz -> 100hz, 200ms)
   - Level complete: ascending arpeggio (300, 400, 500, 600hz, 400ms total)
   - Character switch: quick click (800hz, 30ms)
   - Exit reached: gentle chime (600hz, 150ms)
4. Use SDL2 AudioCallback with a simple mixer that blends active sounds
5. `playSound*(sound: SoundKind)` proc called from game.nim at appropriate moments
6. Wire into game.nim: play jump sound when jumping, land sound when triggerLanding, death on respawn, complete on level win, switch on character change

Keep it simple — procedural sine waves, no WAV files needed.

## Acceptance criteria
- Sound effects play at correct game moments
- No audio glitches or pops
- Audio can be generated without external files
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects/.scriptorium/logs/0018/attempt-01.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects/.scriptorium/logs/0018/attempt-01.last_message.txt\n
### Agent Last Message
```text
:

**`src/systems/audio.nim`** (new) — SDL2 AudioCallback mixer generating procedural sine waves:
- Jump: 300→500 Hz rising glide, 80ms
- Land: 100 Hz with exponential decay, 50ms  
- Death: 400→100 Hz descending, 200ms
- Level complete: ascending arpeggio 300/400/500/600 Hz, 400ms total
- Character switch: 800 Hz click, 30ms
- Exit reached: 600 Hz gentle chime, 150ms
- 5ms fade-in/fade-out on all sounds to prevent pops
- Up to 16 simultaneous voices; `lockAudio()` protects shared state from the callback thread

**Guarded by `-d:withAudio`** — SDL2 imports are conditional, so unit tests compile and run without needing libSDL2 in the system path. The `make build` target passes `-d:withAudio`; tests do not.

**Wired into:**
- `input.nim` — jump sound on each successful jump, char switch sound when switching
- `game.nim` — death on respawn, land sound from new `PhysicsResult.landedCharacters`, exit reached when a character newly touches their exit, level complete on win
- `together.nim` — `initAudio()` after SDL init, `shutdownAudio()` before quit

**All tests pass** (including the pre-existing `test_input.nim` which now also benefits from the no-SDL2-in-tests approach).
```

### Agent Stdout Tail
```text
itch sound when switching\n- `game.nim` — death on respawn, land sound from new `PhysicsResult.landedCharacters`, exit reached when a character newly touches their exit, level complete on win\n- `together.nim` — `initAudio()` after SDL init, `shutdownAudio()` before quit\n\n**All tests pass** (including the pre-existing `test_input.nim` which now also benefits from the no-SDL2-in-tests approach).","stop_reason":"end_turn","session_id":"4756b38e-309c-489d-927d-b9c1c5adfbb9","total_cost_usd":2.995249500000001,"usage":{"input_tokens":73,"cache_creation_input_tokens":112434,"cache_read_input_tokens":5465052,"output_tokens":50113,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":112434,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":95,"outputTokens":52490,"cacheReadInputTokens":5631340,"cacheCreationInputTokens":138190,"webSearchRequests":0,"costUSD":2.995249500000001,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"3cf2d2fc-00a8-450b-95f5-d3e485687c70"}
```

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 2\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects/.scriptorium/logs/0018/attempt-02.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects/.scriptorium/logs/0018/attempt-02.last_message.txt\n
### Agent Last Message
```text
The merge queue entry has been created and pushed. The implementation is complete:

- **PR #5** is open at `https://github.com/Wal33D/together-nim/pull/5` with branch `scriptorium/ticket-0018`
- **Merge queue entry** created at `queue/merge/pending/0001-0018.md` and pushed to master

The ticket implementation includes:
- `src/systems/audio.nim`: SDL2 audio callback with procedural sine wave generation for all 6 sounds
- `src/game.nim`: wired death, land, exit reached, and level complete sounds
- `src/systems/input.nim`: wired jump and character switch sounds
- `src/together.nim`: `initAudio()`/`shutdownAudio()` calls
- `-d:withAudio` guard so tests pass without SDL2 audio dependency
```

### Agent Stdout Tail
```text
t.nim`: wired jump and character switch sounds\n- `src/together.nim`: `initAudio()`/`shutdownAudio()` calls\n- `-d:withAudio` guard so tests pass without SDL2 audio dependency","stop_reason":"end_turn","session_id":"64612d08-33f6-4518-9a3c-0a793b57d5d8","total_cost_usd":1.3287357500000003,"usage":{"input_tokens":64,"cache_creation_input_tokens":58020,"cache_read_input_tokens":2744287,"output_tokens":12707,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":58020,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":64,"outputTokens":12707,"cacheReadInputTokens":2744287,"cacheCreationInputTokens":58020,"webSearchRequests":0,"costUSD":1.2316581000000002,"contextWindow":200000,"maxOutputTokens":32000},"claude-haiku-4-5-20251001":{"inputTokens":46,"outputTokens":2223,"cacheReadInputTokens":229954,"cacheCreationInputTokens":50337,"webSearchRequests":0,"costUSD":0.09707764999999999,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"aca48292-b3d2-434d-88b3-c5f1ae50c428"}
```

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 3\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects/.scriptorium/logs/0018/attempt-03.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0018-audio-sound-effects/.scriptorium/logs/0018/attempt-03.last_message.txt\n
### Agent Last Message
```text
The `submit_pr` call succeeded. The merge request has been enqueued.

**Summary:** Ticket 0018 is complete. The implementation was already committed in the previous attempt (`171b736`). The work includes:

- `src/systems/audio.nim` — procedural sine wave mixer using SDL2 raw audio callbacks, with all 6 sound effects (jump, land, death, level complete, character switch, exit reached)
- `src/game.nim` — wired with death, land, exit reached, and level complete sounds
- `src/systems/input.nim` — wired with jump and character switch sounds  
- `src/together.nim` — `initAudio()`/`shutdownAudio()` calls
- `Makefile` — `-d:withAudio` flag
- `tests/test_audio.nim` — all tests passing
```

### Agent Stdout Tail
```text
audio callbacks, with all 6 sound effects (jump, land, death, level complete, character switch, exit reached)\n- `src/game.nim` — wired with death, land, exit reached, and level complete sounds\n- `src/systems/input.nim` — wired with jump and character switch sounds  \n- `src/together.nim` — `initAudio()`/`shutdownAudio()` calls\n- `Makefile` — `-d:withAudio` flag\n- `tests/test_audio.nim` — all tests passing","stop_reason":"end_turn","session_id":"9c676ed8-6910-452e-b7b6-00abfeeafebf","total_cost_usd":0.71466495,"usage":{"input_tokens":54,"cache_creation_input_tokens":29467,"cache_read_input_tokens":1588689,"output_tokens":8493,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":29467,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":54,"outputTokens":8493,"cacheReadInputTokens":1588689,"cacheCreationInputTokens":29467,"webSearchRequests":0,"costUSD":0.71466495,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"b8e0403c-61c6-4d6a-b02d-661e4ba52895"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 137
- Wall Time: 5m0s

## Merge Queue Success
- Summary: Implement procedural sine wave sound effects via SDL2 audio callbacks\n
### Quality Check Output
```text
y has 10 levels
  [OK] level 6 introduces bruno
  [OK] level 6 has requiresHeavy button
  [OK] level 6 has three exits
  [OK] level 8 introduces cara
  [OK] level 9 has all four characters
  [OK] level 10 has trust narration
--- tests/test_particles.nim ---

[Suite] particle system
  [OK] emit adds particles to empty system
  [OK] emit respects MAX_PARTICLES cap
  [OK] emitted particles have positive life
  [OK] emitted particles have positive maxLife
  [OK] emitted particles have positive size
  [OK] update reduces particle life
  [OK] update removes dead particles
  [OK] update moves particles
  [OK] emit with count 0 adds no particles
  [OK] update on empty system does not crash
--- tests/test_physics.nim ---

[Suite] intersects (AABB)
  [OK] overlapping rects intersect
  [OK] touching edge rects do not intersect
  [OK] separated rects do not intersect
  [OK] one rect inside another intersects
  [OK] identical rects intersect
  [OK] horizontal separation means no intersection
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
--- tests/test_placeholder.nim ---

[Suite] together placeholder
  [OK] project compiles

$ make integration-test
No integration tests found in tests/integration_*.nim
```

## Metrics
- wall_time_seconds: 2577
- coding_wall_seconds: 1565
- test_wall_seconds: 2
- attempt_count: 3
- outcome: done
- failure_reason: 
- model: claude-sonnet-4-6
- stdout_bytes: 1360249
