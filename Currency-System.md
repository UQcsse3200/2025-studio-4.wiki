# Description

# Key Components

## `CurrencyComponent`
A component that stores the type and value of a currency item. Each `CurrencyComponent`is associated with exactly one `CurrencyType`. For example, a metal scrap worth 1 unit would be represented here.
- Method `getType` returns the type of this currency.
- Method `getValue` returns the currency value.

## `CollectibleComponent`
A component that makes an entity collectible by the player. It checks for clicks near the entity and, if collected, triggers events such as `collectCurrency`so that the manager can update totals.

- Method `update` handles player interaction for collecting the entity.
- Method `getCamera` gets the camera from the current Renderer.
- Method `isCollected` returns true if the component has been collected, false otherwise.

## `CurrencyManagerComponent`
A component that tracks all the currencies collected by the player. It maintains a list of currency entities and a map of `CurrencyType → amount`. It listens for `collectCurrency`events and updates the player’s currency balance. It also triggers the `updateScrap` event to refresh the UI display.

- Method `addCurrencyAmount` adds a specified amount of the given currency type.
- Method `subtractCurrencyAmount` subtracts a specified amount of the given currency type.
- Method `getCurrencyAmount` returns the current amount of the specified currency or 0 if none exists.
- Method `addCurrencyEntity` adds the currency entity to the list if it is not already present.
- Method `getCurrencyList` returns the current list of currency entities.
- Method `collectCurrency` increments the counter and triggers to update UI.

## `CurrencyFactory`
A utility class for creating currency entities. It combines `CurrencyComponent`, `CollectibleComponent`, and rendering into a complete `Entity`. For example, `createMetalScrap` produces a metal scrap entity with default values.

- Method `createCurrency` creates a new currency entity with the given parameters and returns a fully initialized currency entity.
- Method `createMetalScrap` returns a currency entity representing a piece of metal scrap.

## `CurrencyType `(enumeration)
An enum representing the different types of currency in the game, currently it includes `METAL_SCRAP`.

# Design Process
- **Factory Pattern** → `CurrencyFactory` encapsulates creation logic, ensuring consistency and easier extension.

- **Observer Pattern** → Event system decouples `collectCurrency` from UI updates.

- **Component Pattern (ECS)** → Flexible entity composition with `CurrencyComponent`, `CollectibleComponent`, etc.

- **MVC Separation** → Game logic (currency) is independent of UI rendering.

# Currency Types

## Metal Scrap (Common)
A basic and plentiful resource, scavenged from the battlefield. Useful for early upgrades and essential constructions.
<img width="512" height="512" alt="metal-scrap-currency" src="https://github.com/user-attachments/assets/b8d6f550-61ef-4ac5-ba90-e39d52dd5781" />

## Titanium Core (Rare)
A rare and valuable resource, often obtained from tougher enemies. Needed for powerful upgrades and advanced technology.
<img width="512" height="512" alt="titanium_core" src="https://github.com/user-attachments/assets/b4a68c9f-f87d-4a75-bcbf-118564b214c4" />

## Neurochip (Epic)
A highly advanced implant once designed to enhance human intelligence, now repurposed by AI to control and outsmart its creators. Extremely rare and vital for high-level upgrades.

<img width="512" height="512" alt="neurochip" src="https://github.com/user-attachments/assets/d2006f1d-04ee-4cd2-ab9f-e202f1a7cb39" />

# UML Diagram
![Sprint1](https://github.com/user-attachments/assets/6a297894-564d-4008-8e4d-a28210209a4a)
* `Component`: The superclass for all components in the game.


# Test Plan

In order to ensure the currency system and the game run safely, we will validate the following:

## Unit testing

### Testing Metrics
| Component | Code Coverage (Sonarcloud) |
| :--- | :--: |
| CurrencyComponent | 100% |
| CurrencyFactoryComponent | 88.9% |
| CurrencyManagerComponent | 100% |
| CollectibleComponent | 84.4% |

### `CurrencyComponentTest`

- Verify that the getters `getType` and `getValue` for currency value and type return the correct results.

### `CurrencyManagerComponentTest`  
- Ensure currency types and their quantities are tracked and updated correctly. 
- Ensure methods `addCurrencyAmount` and `subtractCurrencyAmount` increment and decrement correctly.
- Verify that method `addCurrencyEntity` adds currency entities to `currencyList` correctly and does not add the same entity twice.
- Ensure method `getCurrencyList` returns correct list.
- Ensure method `collectCurrency` successfully increments counter and triggers to update UI. 

### `CollectibleComponentTest`  
- Verify that currencies can only be collected when the user clicks within the defined radius, and not otherwise.  
- Tested via **unit tests** and **visual validation** during gameplay.

### `CurrencyFactoryTest`
- Ensure methods `createCurrency` and `createMetalScrap` with expected values and positions.

## Behavioral testing

### **Counter updates**  
   - Ensure the currency counter increments correctly as currencies are collected.  
   - Tested via **visual validation** during gameplay.  

### **UI updates**  
   - Confirm that the UI reflects the updated counter in real time as currencies are collected.  
   - Tested via **visual validation** during gameplay.



## Testing Videos
### Currency counter increments when collecting metal scraps working as expected.
![2025-09-02 15-56-56](https://github.com/user-attachments/assets/162af182-94a2-4a35-a99f-836435705e20)
