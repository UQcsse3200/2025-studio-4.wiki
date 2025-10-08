# Description

The Game State Service is a persistent service accessed via `ServiceLocator`. It stores and manages gameplay state across screens: total stars, hero unlocks/selection, and any win-based rewards. The state is reset when starting a new game.

# API
- `int getStars()`: Returns the current number of stars held.
- `void setStars(int newStars)`: Set total stars.
- `updateStars(int increment)`: Increments the number of stars held by the given number
- `boolean spendStars(int amount)`: Deduct stars if affordable, returns `true` on success, `false` otherwise.
- `void rewardStarsOnWin()`: Apply win reward (uses current base health if available).
- `void rewardStarsByHealth(double healthPercent)`: Grant stars based on % health remaining.
-  `void setBase(Entity player)`: Register the current base entity (for health tracking).
# Hero System
- `enum HeroType { HERO, ENGINEER }`: Define available hero types.
- `void setHeroUnlocked(HeroType hero)`: Set hero as unlocked.
- `void setSelectedHero(HeroType type)`: Set the active hero.
- `HeroType getSelectedHero()`: Get the active hero.

## Lifecycle
- On initial game start, a fresh instance is created and registered.
- On `New Game`, the old instance is discarded and replaced with a new one, resetting stars, and unlocked heroes.

## Reward logic
- Rewards on win now scale with remaining health percentage rather than a fixed/tiered payout.
- Call `rewardStarsOnWin()` on win: 80–100% -> 3★, 50–79% -> 2★, 1–49% -> 1★, 0% -> 0★. 

## Extending 
Add new persistent fields with clear getters/setters/update methods. Common extensions: additional currencies, per-level stats, or other hero progression.


# UML Diagram
<img width="276" height="368" alt="image" src="https://github.com/user-attachments/assets/4817475b-cab9-4b58-886c-edf9122c302d" />
