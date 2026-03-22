# Contextual HUD — character strip, narration typewriter, level indicator

**Area:** menu-ui
**Depends:** 0043

Add transient HUD elements that appear, hold, and fade using tweens.

## What to do

Add HUD state vars in `src/systems/ui.nim`:
```nim
var
  hudCharName: string = ""
  hudCharNameAlpha: float = 0.0
  hudCharNameX: float = -200.0
  hudCharNameTimer: float = 0.0
  narrationText: string = ""
  narrationDisplayLen: int = 0
  narrationAlpha: float = 0.0
  narrationTimer: float = 0.0
  levelLabelAlpha: float = 0.0
  levelLabelTimer: float = 0.0
  levelLabelText: string = ""
```

### Character info strip

On character switch:
1. Set `hudCharName`; tween X -200 to 20 over 0.2s `easeOutCubic`, tween alpha 0 to 1 over 0.15s
2. Hold 2s (`hudCharNameTimer -= dt`)
3. On expiry: tween X back to -200 and alpha to 0 over 0.2s

Draw: left side of screen, ~30px from top. Character name + color swatch rect.

### Narration ribbon

On new narration text:
1. Set full text; `narrationDisplayLen = 0`; `narrationAlpha = 1.0`
2. Each frame: `narrationDisplayLen = min(narrationDisplayLen + int(40 * dt + 0.5), narrationText.len)` (~40 chars/sec)
3. On complete: hold for `max(2.0, narrationText.len.float / 10.0)`
4. On hold expiry: tween `narrationAlpha` to 0 over 0.3s

Draw: bottom-center strip. Show `narrationText[0..<narrationDisplayLen]`.

### Level indicator

On level load:
1. Set `levelLabelText = "Level X — Act Name"`; tween alpha 0 to 1 over 0.3s
2. Hold 3s; tween alpha 1 to 0 over 0.5s

Draw: top-center briefly after level start.

## Files

`src/systems/ui.nim`

## Testing

Visual: switch characters — name strip slides in, holds, slides out. Start level with narration — typewriter reveal then fade. Level label appears and fades after 3s.

**Worktree:** /Users/waleedjudah/Documents/GitHub/together-nim/.scriptorium/worktrees/tickets/0049-contextual-hud

## Prediction
- predicted_difficulty: medium
- predicted_duration_minutes: 18
- reasoning: Single-file change in ui.nim but implements three distinct animated HUD subsystems (character strip, narration typewriter, level indicator), each with tween-driven state machines; well-specified formulas reduce ambiguity but wiring into game events adds moderate integration risk.
