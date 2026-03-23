**Filename:** 0125-isolation-timer-loneliness-glow-pulse.md
**Area:** limbic-resonance
**Priority:** high

## Isolation timer and loneliness glow pulse

### What exists

Characters track `glowScale` and `glowAlpha`, which lerp toward dim
values when alone (`minDistToNearest > ProximityGlowRange`). There is no
temporal dimension: the glow looks the same whether a character has been
alone for 0.1 s or 10 s.

### What to do

**`src/entities/character.nim`**

Add one field to `Character`:

```nim
isolationTimer*: float   # seconds without any neighbour within 200 px; resets on contact

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0125-limbic-resonance
