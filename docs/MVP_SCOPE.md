# MVP_SCOPE.md

## Goal of the MVP
Build the smallest version of **Be The Spark** that is actually playable in about two days by beginners.

This MVP should prove the core idea:
**move as the spark, fix the community, avoid danger, and finish with a score/result screen.**

## What the MVP WILL include

### 1. One map only
- Use **one coastal village map**.
- It can be very simple.
- It can use plain colored shapes or placeholder sprites.

### 2. One player character
- A spark that the player moves around.
- Movement can be keyboard first.
- Input should be written so joystick/Pico can be added later.

### 3. One interact button
- One button to interact with nearby objects.
- The same button can repair, clean waste, or activate a renewable node.

### 4. Three object types
The player must be able to complete these three gameplay actions:
- **Repair Node**: restores damaged infrastructure.
- **Waste Node**: removes waste/inefficiency.
- **Renewable Node**: choose between **wind** and **solar**.

### 5. One simple map-specific learning moment
- This map is **coastal**.
- On this map, **wind is the better renewable choice**.
- Solar is allowed, but gives fewer points / weaker meter improvement.

### 6. One hazard only
- Use **Smog Blob** as the only hazard.
- It moves around and hurts the player on contact.
- Keep its movement simple.

### 7. One health system
- The player has health.
- Contact with the hazard lowers health.
- If health reaches zero, the player loses.

### 8. One simple score system
Score should go up for:
- repairing nodes
- clearing waste
- activating the renewable node
- choosing the better renewable option
- finishing the map

### 9. Four simple SDG-style result meters
Show these at the end:
- Access
- Reliability
- Affordability
- Clean Energy

These do not need to be deeply simulated.
They only need to update logically based on completed actions.

### 10. Title and end screens
- Title screen with Start button
- Win screen
- Lose screen
- Restart button

## What the MVP will NOT include
- Multiple maps
- Save/load system
- Old Game flow
- Multiple hazards
- Complex enemy AI
- Cabinet LED output
- Full Pico hardware loop
- Fancy art
- Audio polish
- Advanced balancing

## Exact win condition
The player wins when all three required objective categories are complete:
- all repair nodes fixed
- all waste nodes cleared
- renewable node completed

## Exact lose condition
The player loses when health reaches 0.

## Standard for success after two days
At the end of the two days, success means:
- the game opens
- the player can move
- the player can interact with all three node types
- the smog hazard can damage the player
- the game can end in win or loss
- the result screen shows score and the four meters

That is enough.
