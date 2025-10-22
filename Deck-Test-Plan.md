# Deck Test Plan

In order to ensure the deck feature (including `CurrencyBookDeckComponent`, `EnemyBookDeckComponent`, and `TowerBookDeckComponent`) and the game run safely, we will validate the following:

## Unit testing

### Testing Metrics
| Component | Code Coverage (Sonarcloud) |
| :--- | :--: |
| CurrencyBookDeckComponent | 100% |
| EnemyBookDeckComponent | 100% |
| TowerBookDeckComponent | 100% |
| HeroBookDeckComponent | 100% |

### `DeckComponentTest`
- Verify that `getStats` returns the correct mapping of `StatType → value`.  
- Confirm that all `StatType` entries exist for each deck type.  
- Ensure that `StatType` values like `NAME`, `LORE`, `TEXTURE_PATH`, and `LOCKED` are correctly populated.  

### `CurrencyBookDeckComponentTest`
- Ensure that name, lore, texture path, and sound are stored and retrievable correctly.  
- Validate that all currency-related `StatType` entries exist and are accurate.

### `EnemyBookDeckComponentTest`
- Verify all enemy stats (health, damage, speed, traits, role, currency, lore, points, weakness, resistance, texture path, locked) are stored correctly.  
- Confirm that `StatType` keys in `getStats` match the expected set.  
- Check that enemies with `locked = true` are correctly flagged.  

### `TowerBookDeckComponentTest`
- Verify tower stats (damage, range, cooldown, projectile speed, projectile life, resource costs, lore, texture path, locked) are stored correctly.  
- Confirm that `StatType` entries are correctly mapped.  
- Ensure `locked` field is correctly reflected in `StatType.LOCKED`.  

### `HeroBookDeckComponentTest`
- Verify all enemy stats (name, health, damage, lore, texture path, projectile speed, projectile life) are stored correctly.  
- Confirm that `StatType` keys in `getStats` match the expected set.  

## Behavioral testing

### **Deck selection**
- Ensure selecting a deck in `BookDisplay` triggers the correct `changeData` event.  
- Ensure the right panel displays the correct stats (image, name, lore, and other stats) for the selected deck.  
- Tested via **visual validation** in gameplay.

### **UI rendering**
- Verify that images, labels, and stats render correctly in the right part of game screen.  

## Testing Videos
### Selecting a tower deck displays its image and stats correctly
Link: https://www.youtube.com/watch?v=VzQNWqxk_R8
[![Selecting a tower deck displays its image and stats correctly](https://img.youtube.com/vi/VzQNWqxk_R8/0.jpg)](https://www.youtube.com/watch?v=VzQNWqxk_R8)

### Selecting an enemy deck updates the right panel stats
Link: https://www.youtube.com/watch?v=OvQhFV_vgjY
[![Selecting an enemy deck updates the right panel stats](https://img.youtube.com/vi/OvQhFV_vgjY/0.jpg)](https://www.youtube.com/watch?v=OvQhFV_vgjY)


