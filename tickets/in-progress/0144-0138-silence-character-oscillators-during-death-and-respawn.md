---
id: "0138"
title: "Silence character oscillators during death and respawn"
filename: "0138-oscillator-silence-on-death.md"
area: limbic-resonance
priority: medium
status: ready
---

# 0138 · Silence character oscillators during death and respawn

**Area:** limbic-resonance
**Priority:** medium

## Problem

When a character is dying or respawning, `game.nim` skips that character in the proximity distance loop (lines ~897-898), leaving `minDists[i]` at the sentinel value `1e9`. `setCharacterDistance(i, 1e9)` is still called, which places the oscillator in the "far away / alone" branch: it plays an intermittent faint tone at 0.03 amplitude on the on/off duty cycle. Dead characters should be silent — a voice that goes quiet on death and returns on rebirth.

## What to do

**In `src/systems/audio.nim`:**

Add a new exported proc `setCharacterActive*(charIdx: int, active: bool)`:
```nim
proc setCharacterActive*(charIdx: int, active: bool) =
  ## Immediately mute a character oscillator when inactive (dying/respawning).
  if not gAudioOpen: return
  if charIdx < 0 or charIdx > 5: return
  discard pthread_mutex_lock(addr gAudioMutex)
  if not active:
    gCharOscillators[charIdx].targetAmp = 0.0
  discard pthread_mutex_unlock(addr gAudioMutex)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0144-0138-silence-character-oscillators-during-death-and-respawn

## Prediction
- predicted_difficulty: easy
- predicted_duration_minutes: 10
- reasoning: Adds a small 7-line exported proc to audio.nim and hooks it into existing death/respawn logic in game.nim; oscillator infrastructure already exists, minimal integration risk, one attempt expected.
