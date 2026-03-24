---
id: "0117"
title: "Add sinusoidal ease unit test for moving platforms"
filename: "0117-moving-platform-ease-test.md"
area: audio-gameplay
status: ready
---

**Area:** audio-gameplay

## Context

`updateMovingPlatforms` in `src/systems/physics.nim` uses a cosine ease:

```nim
let t = (1.0 - cos(mp.progress * PI)) / 2.0

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0120-audio-gameplay
