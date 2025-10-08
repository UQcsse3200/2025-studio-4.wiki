# Description
The **Book System** introduces a guidebook that provides detailed information about towers, enemies, and currencies used in the main game. It follows an ECS-based design, where components handle the book’s display and interactive UI logic. Each book entry presents comprehensive details—such as stats, lore, images, and resource costs—for every type of tower, enemy, and currency in a structured and visually consistent manner.

# Key Components

## `MainBookDisplay` and `MainBookDisplayActions`
A component that displays a menu of books and provides navigation to each book category: Towers, Enemies, and Currencies.

- Method `renderBackground` loads the image to fill the screen.
- Method `renderContentList` builds the main button row (Enemies, Currencies, Towers). When click those button, it will trigger the event `goToEnemy`, `goToCurrency`, and `goToTower` and set screen to corresponding book page.
- Method `renderExitButton` creates the exit button to the main menu page.

## `BookComponent`

## `BookDisplay` and `BookDisplayActions`
A component that displays one book category: Towers, Enemies, and Currencies.

- Method `renderBackground` loads the image to fill the screen.
- Method `renderContentList` constructs the left page of the book, which contains a list of clickable images. When an image is clicked, the details of the corresponding entry are displayed on the right page of the book.
- Method `renderRightDeck` updates the right page of the book to display information corresponding to the selected individual.
- Method `renderExitButton` creates the exit button to the book menu page. 
- Method `playSound` retrieves and plays a sound asset
## `CurrencyManagerComponent`
A component that tracks all the currencies collected by the player. It maintains a list of currency entities and a map of `CurrencyType → amount`. It listens for `collectCurrency`events and updates the player’s currency balance. It also triggers the `updateScrap` event to refresh the UI display.

- Method `addCurrencyAmount` adds a specified amount of the given currency type.
- Method `subtractCurrencyAmount` subtracts a specified amount of the given currency type.
- Method `getCurrencyAmount` returns the current amount of the specified currency or 0 if none exists.
- Method `addCurrencyEntity` adds the currency entity to the list if it is not already present.
- Method `getCurrencyList` returns the current list of currency entities.
- Method `collectCurrency` increments the counter and triggers to update UI.
- Method `dropCurrency` updates currency amount on UI when enemy drop currency.
- Method `canAffordAndSpendCurrency` deducts the player's currencies according to the cost map if the player can afford it; otherwise, it returns false and leaves the currencies unchanged.
- Method `refundCurrency` refunds a portion of the cost according to the specified refund rate.
- Method `updateCurrencyUI` updates UI rendering for a specific currency type.
- Method `updateAllCurrencyUI` updates UI rendering for all currency types.

## `CurrencyFactory`
A utility class for creating currency entities. It combines `CurrencyComponent`, `CollectibleComponent`, and rendering into a complete `Entity`.

- Method `createCurrency` creates a new currency entity with the given parameters and returns a fully initialized currency entity.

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
<img width="993" height="1023" alt="Currency drawio" src="https://github.com/user-attachments/assets/b0e7c843-e12f-4054-9f77-fda7472d2afa" />

* `Component`: The superclass for all components in the game.


# Test Plan
https://github.com/UQcsse3200/2025-studio-4/wiki/Currency-System's-Test-Plan