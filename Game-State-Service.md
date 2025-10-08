# Description

The Game State Service is a persistent service accessible via ServiceLocator. It stores information about the current game state and preserves it between screens. Game state includes the player’s total stars, hero unlocks, and levels cleared. The state resets when starting a new game.

## `GameStateService`
Accessed through `ServiceLocator.getGameStateService()`.
Includes methods:
- `getStars()`: Returns the current number of stars held
- `setStars(int stars)`: Sets the current number of stars to the given number
- `updateStars(int increment)`: Increments the number of stars held by the given number
### Lifecycle
- On initial game start, a fresh instance is created and registered.
- On New Game, the old instance is discarded and replaced with a new one, resetting stars.
## Extending

Add new properties to the game state by adding appropriate fields and methods. Methods include getters, setters and update methods.

# UML Diagram
<img width="276" height="368" alt="image" src="https://github.com/user-attachments/assets/4817475b-cab9-4b58-886c-edf9122c302d" />
