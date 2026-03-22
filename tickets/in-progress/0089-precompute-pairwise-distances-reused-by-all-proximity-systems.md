---
id: "0086"
title: "Unify proximity distance computation in game.nim"
filename: "0086-unify-proximity-matrix.md"
area: limbic-resonance
---

**Area:** limbic-resonance

## Goal

Precompute a single distance matrix once per frame and reuse it across all proximity-driven systems (contentment, lean, glow, audio), eliminating the duplicate O(n²) loop.

## Context

`src/game.nim` currently runs the O(n²) character-distance calculation twice per update:

1. **Lines 772–827** — proximity emotional system (contentment, lean, anticipation). Walks all character pairs using two nested loops, computing `sqrt(dx²+dy²)` each time.
2. **Lines 829–890** — proximity glow blending. Repeats the same nested loops to compute `minDists[]` and `nearbyCounts[]`.

The area technical notes explicitly call for: "Precompute a 6×6 distance matrix once per frame in game.nim (15 unique pairs). Store `minDistanceToAny: float` per character. Avoids duplicating distance math across renderer/audio systems."

## What to do

In `src/game.nim`, in the `playing` state update block:

1. Before both proximity loops, compute a distance matrix once:

```nim
# Precompute pairwise distances — reused by all proximity systems.
let n = game.characters.len
var distMatrix = newSeq[float](n * n)
for i in 0..<n:
  for j in 0..<n:
    if i == j:
      distMatrix[i * n + j] = 0.0
    elif i < j:
      let ci = game.characters[i]
      let cj = game.characters[j]
      let dx = (cj.x + float(cj.width) * 0.5) - (ci.x + float(ci.width) * 0.5)
      let dy = (cj.y + float(cj.height) * 0.5) - (ci.y + float(ci.height) * 0.5)
      let d = sqrt(dx * dx + dy * dy)
      distMatrix[i * n + j] = d
      distMatrix[j * n + i] = d
    # j > i: already filled from i < j pass

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0089-precompute-pairwise-distances-reused-by-all-proximity-systems

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file refactor of two O(n²) loops into a shared distance matrix with clear provided code, but touching proximity logic that feeds multiple downstream systems (contentment, lean, glow, audio) adds moderate integration risk requiring careful verification.

## Agent Run
- Model: claude-opus-4-6\n- Backend: claude-code\n- Exit Code: 0\n- Attempt: 1\n- Attempt Count: 1\n- Timeout: none\n- Log File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0089-precompute-pairwise-distances-reused-by-all-proximity-systems/.scriptorium/logs/0089/attempt-01.jsonl\n- Last Message File: /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0089-precompute-pairwise-distances-reused-by-all-proximity-systems/.scriptorium/logs/0089/attempt-01.last_message.txt\n
### Agent Last Message
```text
Done. The change precomputes a shared `distMatrix` (flat `n*n` seq) once per frame using the symmetric `i < j` trick, then both the proximity emotional system and glow blending loops read from it via `distMatrix[i * n + j]` instead of recomputing `sqrt(dx² + dy²)`. The `dx`/`dy` computation is kept only where still needed (anticipation dot product). All existing tests pass.
```

### Agent Stdout Tail
```text
128984,"num_turns":18,"result":"Done. The change precomputes a shared `distMatrix` (flat `n*n` seq) once per frame using the symmetric `i < j` trick, then both the proximity emotional system and glow blending loops read from it via `distMatrix[i * n + j]` instead of recomputing `sqrt(dx² + dy²)`. The `dx`/`dy` computation is kept only where still needed (anticipation dot product). All existing tests pass.","stop_reason":"end_turn","session_id":"1986a933-907d-48c4-a05a-275350ec868c","total_cost_usd":0.5210040000000001,"usage":{"input_tokens":18,"cache_creation_input_tokens":25564,"cache_read_input_tokens":408128,"output_tokens":6283,"server_tool_use":{"web_search_requests":0,"web_fetch_requests":0},"service_tier":"standard","cache_creation":{"ephemeral_1h_input_tokens":25564,"ephemeral_5m_input_tokens":0},"inference_geo":"","iterations":[],"speed":"standard"},"modelUsage":{"claude-opus-4-6":{"inputTokens":18,"outputTokens":6283,"cacheReadInputTokens":408128,"cacheCreationInputTokens":25564,"webSearchRequests":0,"costUSD":0.5210040000000001,"contextWindow":200000,"maxOutputTokens":64000}},"permission_denials":[],"fast_mode_state":"off","uuid":"43f2a46f-bfcd-49d3-8b04-5c9e765147c5"}
```

## Review
**Review:** approved
- Model: claude-sonnet-4-6
- Backend: claude-code
- Exit Code: 0
- Wall Time: 58s
