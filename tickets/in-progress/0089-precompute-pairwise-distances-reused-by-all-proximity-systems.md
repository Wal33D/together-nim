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
