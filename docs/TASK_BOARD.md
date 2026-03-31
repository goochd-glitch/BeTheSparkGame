# TASK_BOARD.md

## How to use this file
This file is the simple work split.
If a task is owned by one person, the other person should avoid editing those same files unless necessary.

---

## Person A - Player + Hazard

### Task A1
Build player movement
Files likely touched:
- scenes/game.tscn
- scripts/player.gd

Done when:
- player moves around the map
- camera/view is usable

### Task A2
Build health and damage
Files likely touched:
- scripts/player.gd
- scripts/smog_blob.gd
- scripts/hud.gd

Done when:
- smog blob contact lowers health
- HUD shows health
- health reaching 0 can trigger lose state

### Task A3
Build interact input
Files likely touched:
- scripts/player.gd
- scripts/repair_node.gd
- scripts/waste_node.gd
- scripts/renewable_node.gd

Done when:
- player can trigger nearby node interactions using one button

### Task A4
Build smog blob movement
Files likely touched:
- scripts/smog_blob.gd
- scenes/game.tscn

Done when:
- smog blob moves in a simple repeatable way
- touching it damages player

---

## Person B - World + Score + Screens

### Task B1
Build title screen
Files likely touched:
- scenes/main_menu.tscn
- scripts/main_menu.gd

Done when:
- game opens to title screen
- start button opens the main game

### Task B2
Build world nodes
Files likely touched:
- scenes/game.tscn
- scripts/repair_node.gd
- scripts/waste_node.gd
- scripts/renewable_node.gd

Done when:
- each node type exists
- each can move from incomplete to complete state

### Task B3
Build score and meter logic
Files likely touched:
- scripts/game_manager.gd
- scripts/hud.gd

Done when:
- score updates correctly
- meter values update correctly
- objectives can be counted

### Task B4
Build end screen
Files likely touched:
- scenes/end_screen.tscn
- scripts/end_screen.gd
- scripts/game_manager.gd

Done when:
- game can end in win or loss
- final score and meters appear
- restart works

---

## Shared rules
- Do not both edit `scripts/game_manager.gd` at the same time if possible.
- Commit after each completed task.
- Push often.
- Pull before starting a new task.

## Suggested first order
1. B1 title screen
2. A1 movement
3. B2 nodes
4. A3 interact input
5. A4 smog blob
6. A2 health/damage
7. B3 score/meters
8. B4 end screen
