# Add atmospheric background effects

**Area:** effects

Create atmospheric background rendering in the renderer or a new `src/systems/atmosphere.nim`:
1. Subtle gradient background instead of flat color — dark blue at top to slightly lighter at bottom
2. Floating particles in background (very slow, very transparent, 10-15 particles)
   - Small dots that drift slowly upward or sideways
   - Colors matching the characters in the current level (very faded, alpha ~20-30)
   - Respawn at random positions when they drift off screen
3. Faint "light shafts" — 2-3 vertical semi-transparent rectangles that slowly drift
4. Update these effects each frame in game.update()
5. Render them BEHIND platforms but AFTER the background clear

## Acceptance criteria
- Background has subtle depth instead of flat color
- Floating particles create a living atmosphere
- Effects are subtle and don't distract from gameplay
- `make test` passes

**Worktree:** /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0017-background-atmosphere

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 20
- reasoning: New atmosphere module with gradient, particles, and light shafts requires multi-file changes (new system file + integration into game.nim/renderer), moderate logic for particle lifecycle and rendering order, but no cross-module dependencies or complex integration risk.

## Agent Run
- Model: claude-sonnet-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0017-background-atmosphere/.scriptorium/logs/0017/attempt-01.jsonl\n- Last Message File: /var/folders/ys/98yrt60d6dz7l3ml2s6p45480000gn/T/scriptorium/together-nim-31dcad70cc70b542/worktrees/tickets/0017-background-atmosphere/.scriptorium/logs/0017/attempt-01.last_message.txt\n
### Agent Last Message
```text
 complete and committed. The `submit_pr` MCP tool doesn't appear to be available in this session. Here's a summary of what was done for ticket `0017`:

**Atmospheric background effects implemented:**

1. **`src/systems/atmosphere.nim`** (new) — data types and update logic:
   - `Atmosphere` type with 12 floating particles + 3 light shafts
   - Particles use faded character colors (alpha 20–30), drift slowly upward, respawn at bottom when off-screen
   - Light shafts are very transparent vertical rectangles that drift horizontally and wrap around

2. **`src/game.nim`** — `Atmosphere` added to `Game` struct, initialized in `loadLevel` with level character colors, updated each frame via `game.atmosphere.update(scaledDt)`

3. **`src/systems/renderer.nim`** — `renderAtmosphere` proc added: draws 16-band gradient (lighter blue at top → `BG_COLOR` at bottom), then light shafts, then particles with blend mode — all called at the start of `renderGameplay` before platforms

4. **`tests/test_atmosphere.nim`** (new) — 11 tests covering init, particle count, alpha ranges, update movement, respawn, and shaft wrap-around

All 11 new tests pass alongside the full existing test suite.
```

### Agent Stdout Tail
```text
mosphere` proc added: draws 16-band gradient (lighter blue at top → `BG_COLOR` at bottom), then light shafts, then particles with blend mode — all called at the start of `renderGameplay` before platforms\n\n4. **`tests/test_atmosphere.nim`** (new) — 11 tests covering init, particle count, alpha ranges, update movement, respawn, and shaft wrap-around\n\nAll 11 new tests pass alongside the full existing test suite.","stop_reason":"end_turn","session_id":"68c63513-2798-498b-8a8a-9f1149a34604","total_cost_usd":0.7362834,"usage":{"input_tokens":35,"cache_creation_input_tokens":50556,"cache_read_input_tokens":1081778,"output_tokens":14804,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":50556,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-sonnet-4-6":{"inputTokens":35,"outputTokens":14804,"cacheReadInputTokens":1081778,"cacheCreationInputTokens":50556,"webSearchRequests":0,"costUSD":0.7362834,"contextWindow":200000,"maxOutputTokens":32000}},"permission_denials":[],"fast_mode_state":"off","uuid":"261e7d97-4aa9-4326-bc1e-98a3c094be9e"}
```
