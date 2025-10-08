# Description

The **Game State Service** manages persistent, cross-screen gameplay data such as **star currency**, **hero unlocks/selection**, and **win rewards**.  
It acts as a centralised storage system, ensuring that important game information is maintained between scenes and reset correctly when starting a **New Game**.  

Stars are awarded after wins based on **% health remaining**, used to **unlock heroes**, and displayed/consumed in UI screens like the **Upgrade Menu**.  
Hero unlock and selection states are also stored here, keeping gameplay and UI consistent across systems.

# Key Components  

## `Star Currency`  
Tracks and manages the player's total stars.  
- **Field** `stars`: The current number of stars the player holds.  
- **Method** `getStars()`: Returns the current star count.  
- **Method** `setStars(int stars)`: Sets the total number of stars.  
- **Method** `updateStars(int increment)`: Adds or subtracts stars by a given amount.  
- **Method** `spendStars(int amount)`: Deducts stars if the player can afford it. Returns `true` if successful, otherwise `false`.  

## `Health-Based Win Rewards`  
Awards stars based on how much health the player or base has remaining at the end of a win.  
- **Method** `rewardStarsOnWin()`: Calculates reward based on the registered base’s current health.  
- **Method** `rewardStarsByHealth(double healthPercent)`: Directly rewards stars based on a given percentage.  
- **Reward tiers:**  
  - 80–100% → **3★**  
  - 50–79% → **2★**  
  - 1–49% → **1★**  
  - 0% → **0★**  
- **Method** `setBase(Entity player)`: Registers the base entity for health tracking during win calculations.  

## `Hero Unlocks & Selection`  
Manages hero unlocks, purchases, and currently selected heroes.  
- **Enum** `HeroType { HERO, ENGINEER }`: Defines available hero types.  
- **Method** `setHeroUnlocked(HeroType hero)`: Marks a hero as unlocked.  
- **Method** `isHeroUnlocked(HeroType hero)`: Returns whether the given hero is unlocked.  
- **Method** `setSelectedHero(HeroType type)`: Sets the currently selected hero (must be unlocked).  
- **Method** `HeroType getSelectedHero()`: Returns the currently selected hero.  
- **Method** `boolean tryUnlockHero(HeroType hero, int cost, boolean autoSelect)`:  
  Attempts to spend stars to unlock a hero and optionally select them if successful.  

# Hero Unlock Integration  
Stars serve as the main **currency** for unlocking heroes.  
`GameStateService` owns both unlock and selection state to ensure consistency across all game screens.  

### Typical Flow  
1. Check if the hero is already unlocked using `isHeroUnlocked(hero)`.  
2. Attempt to unlock via `tryUnlockHero(hero, cost, true)` or manually:  
   - Check stars with `getStars()` or `spendStars(cost)`.  
   - Unlock with `setHeroUnlocked(hero)`.  
   - Select with `setSelectedHero(hero)`.  
3. UI reads the active hero using `getSelectedHero()`.  

### Behaviour  
- **Atomic Unlock:** If the player lacks sufficient stars, the hero will not unlock.  
- **Selection Validation:** Players can only select unlocked heroes.  
- **Persistence:** Unlocks and selections persist until a new game is started.  
- **Reset:** All hero data resets with a new `GameStateService` instance.  

# Lifecycle  
- On initial game start, a fresh instance is created and registered in the `ServiceLocator`.  
- On **New Game**, the old instance is discarded and replaced, resetting stars, hero unlocks, and selections.  

## Extending 
Add new persistent fields with clear getters/setters/update methods. Common extensions: additional currencies, per-level stats, or other hero progression.

# UML Diagram
<img width="276" height="368" alt="image" src="https://github.com/user-attachments/assets/4817475b-cab9-4b58-886c-edf9122c302d" />
