# PICO_PROTOCOL.md

## Important note
For the first two-day MVP, full Pico integration is NOT required.
The game should work with keyboard input first.

## Why
This reduces risk and lets the team prove the actual game loop first.

## MVP input plan
### Right now
Use keyboard for testing:
- Arrow keys or WASD = move
- E or Space = interact
- Shift = dash if implemented

### Later
Map those same actions to Pico/joystick input.

## Design rule
The game code should think in terms of actions, not hardware.
That means:
- move input
- interact input
- dash input

The hardware source can change later.

## Later hardware targets
### From Pico to game
- movement axis
- interact button
- dash button

### From game to cabinet
- optional LED progress states
- win/lose feedback
- meter/progress feedback

## What to tell Codex
When writing input code, do not hard-code the game around keyboard only.
Use Godot input actions so the input source can later be swapped.

## Minimal input actions to create in Godot
- move_up
- move_down
- move_left
- move_right
- interact
- dash
