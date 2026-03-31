# ARCHITECTURE.md

## Goal
Keep the project structure very small and very clear.

## Recommended scene structure

### `scenes/main_menu.tscn`
Title screen

### `scenes/game.tscn`
Main playable scene
Contains:
- map root
- player
- objectives/nodes
- hazard
- HUD

### `scenes/end_screen.tscn`
Used for win and loss result display

## Recommended script structure

### `scripts/player.gd`
Owns:
- movement
- interact input
- health
- optional dash

### `scripts/repair_node.gd`
Owns:
- whether the repair node is completed
- interaction behavior

### `scripts/waste_node.gd`
Owns:
- whether the waste node is completed
- interaction behavior

### `scripts/renewable_node.gd`
Owns:
- renewable choice
- completion state
- sends score/meter result based on choice

### `scripts/smog_blob.gd`
Owns:
- simple movement
- damage on contact

### `scripts/game_manager.gd`
Owns:
- score
- meter values
- objective counting
- win/lose checks
- scene changes to end screen

### `scripts/hud.gd`
Owns:
- showing health
- showing score
- showing objectives

### `scripts/end_screen.gd`
Owns:
- show final result values
- restart behavior

## Suggested communication pattern
Use simple signals or direct calls.
Do not build a complex event architecture.

Good pattern:
- Node completes an action
- Node tells GameManager
- GameManager updates score/meters/objectives
- HUD refreshes

## Recommended singleton
Optional only if Codex thinks it helps:
- `GameState` autoload for final score/result data between scenes

This is useful for passing result values from the game scene to the end screen.
But if a simpler direct approach works, that is also fine.

## Important simplicity rules
- Keep all gameplay in one main scene for the MVP.
- Avoid premature abstraction.
- Avoid systems that only matter for future features.
- Build for one map now.

## File naming rule
Use lowercase names with underscores.
Examples:
- main_menu.tscn
- repair_node.gd
- smog_blob.gd
