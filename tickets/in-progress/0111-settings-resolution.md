---
**ID:** 0109
**Title:** Add master volume control to settings screen, audio system, and save data
**Area:** settings-resolution
**Priority:** low
**Status:** open
---

## Context

The audio system in `src/systems/audio.nim` uses hardcoded per-sound amplitude
constants. There is no global volume knob and no way to persist a volume
preference. The settings screen currently has three display options (Window
Size, Fullscreen, VSync) but no audio option.

## Task

### 1. `src/systems/audio.nim`

Add a module-level `gMasterVolume: float = 1.0` (range 0.0–1.0, thread-safe is
not required since it is only written from the main thread before the audio
callback reads it). Add an exported setter:

```nim
proc setMasterVolume*(vol: float) =
  ## Set master volume, clamped to 0.0..1.0.
  discard pthread_mutex_lock(addr gAudioMutex)
  gMasterVolume = clamp(vol, 0.0, 1.0)
  discard pthread_mutex_unlock(addr gAudioMutex)

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0111-settings-resolution
