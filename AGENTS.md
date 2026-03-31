# AGENTS.md

## Project
Be The Spark is a small top-down 2D Godot game for a UN SDG 7 exhibit.
The player is a sentient spark restoring energy to an underserved community.

## Main rule
Always build the smallest playable version first.
Do not overbuild.
Do not add extra systems unless the docs explicitly ask for them.

## Read first
Before coding, read these files in `/docs`:
- MVP_SCOPE.md
- GAME_SPEC.md
- ARCHITECTURE.md
- TASK_BOARD.md
- PICO_PROTOCOL.md

## Repo layout
- `docs/` = planning and source-of-truth docs
- `scenes/` = Godot scenes
- `scripts/` = GDScript files
- `assets/` = art, audio, fonts, placeholders
- `pico/` = Pico notes and hardware-side code

## Technical rules
- Use Godot with GDScript.
- Keep logic simple and modular.
- Prefer one script per clear job.
- Prefer exported variables over hard-coded values when tuning gameplay.
- Keep filenames simple and descriptive.
- Do not create complicated save systems, inventories, or UI frameworks unless requested.

## MVP priority
The MVP is only:
1. Title screen
2. One playable map
3. Player movement
4. One interact button
5. One dash / special button if easy
6. Repair nodes
7. Waste nodes
8. One renewable choice node
9. One smog hazard
10. Score + four SDG meters
11. Win/lose end screen

## Out of scope unless specifically requested
- Multiple maps
- Old Game / save files
- Fancy animations
- Polished art pipeline
- Full Pico integration
- Multiple hazard classes beyond the first
- Complex pathfinding if a simpler movement pattern works
- Online features

## Workflow rules
- For non-trivial tasks, plan first.
- State which files you will create or edit before coding.
- After coding, explain what changed in plain English.
- Keep work in small chunks.
- Avoid touching files owned by another teammate unless needed.

## Done means
A task is done only when:
- the project runs
- there are no broken scene/script references
- the requested behavior works in the game
- relevant docs stay consistent

## Testing and review
After making changes:
- say how to test them
- point out any remaining risks
- suggest the next smallest useful step
