# GAME_SPEC.md

## Game name
Be The Spark

## Genre
Top-down 2D arcade-action educational game

## Intended player
Children ages 7-11

## Core fantasy
The player is a living spark restoring clean, reliable energy to an underserved coastal community.

## MVP map
Coastal village

## Player controls
### Required now
- Move: keyboard input
- Interact: one action key

### Nice if easy
- Dash / burst: second action key

## Core objects in the MVP

### PlayerSpark
Purpose:
- controlled by the player
- moves around the map
- interacts with nearby nodes
- takes damage from hazards

### RepairNode
Purpose:
- represents broken infrastructure
- becomes fixed when interacted with

Effect on score/meters:
- score up
- reliability up
- access up a little

### WasteNode
Purpose:
- represents wasteful energy use
- becomes cleared when interacted with

Effect on score/meters:
- score up
- affordability up
- clean energy up a little

### RenewableNode
Purpose:
- represents installing/activating renewable power
- on the coastal map, the player chooses wind or solar

Choice result:
- wind = better result on this map
- solar = still allowed, but lower reward

Effect on score/meters:
- score up
- clean energy up
- access/reliability can also rise slightly

### SmogBlob
Purpose:
- moving hazard
- hurts the player on contact

## Objective list
The player should be able to see a simple objective list on screen:
- Repair all broken grid points
- Clear all waste points
- Activate renewable power

## Win condition
The player wins when:
- all RepairNodes are completed
- all WasteNodes are completed
- the RenewableNode is completed

## Lose condition
The player loses when health is 0.

## Suggested very small map contents
Use something like:
- 2 RepairNodes
- 2 WasteNodes
- 1 RenewableNode
- 1 SmogBlob
- 1 clinic building
- 1 school building
- 1 homes area

These buildings can be mostly visual for the MVP.

## Score model
Suggested score values:
- RepairNode complete: +100
- WasteNode complete: +100
- Renewable wind chosen on coastal map: +200
- Renewable solar chosen on coastal map: +100
- Finish map bonus: +300
- Damage taken: optional small penalty if easy

## Meter model
The four end meters can be simple integers from 0 to 100.

Suggested logic:
- Access increases from repairs + renewable completion
- Reliability increases mainly from repairs
- Affordability increases mainly from clearing waste
- Clean Energy increases mainly from renewable choice and slightly from clearing waste

## UI needed for MVP
### Title screen
- Game title
- Start button
- Quit button optional

### In-game UI
- Health
- Score
- Objective progress

### Renewable choice UI
Very simple popup or prompt:
- Choose Wind
- Choose Solar

### End screen
- Win or Lose label
- Final score
- Access meter
- Reliability meter
- Affordability meter
- Clean Energy meter
- Restart button

## Art standard
Use placeholder art freely.
Simple circles, boxes, icons, and colors are fine.
Function matters more than appearance.
