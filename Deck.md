# Description

The **Deck System** introduces a flexible way to display and manage detailed information about towers, enemies, and currencies within the game. It leverages ECS-based design, with components representing individual cards (`DeckComponent` subclasses), display rendering (`BookDisplay`), and interactive UI logic. Each deck presents information such as stats, lore, images, and resource costs in a structured and visually consistent way.

Three main types of decks exist:

* **Tower Decks**: Present tower stats, projectile info, resource costs, and lore.
* **Enemy Decks**: Show enemy health, damage, speed, traits, role, and background lore.
* **Currency Decks**: Display collectible resources, lore, icons, and associated sounds.

The Deck System uses an **event-driven architecture** to update the UI when the player selects a card, keeping the display synchronized with underlying data.

---

# Key Components

## `DeckComponent`

The base component for all cards in a book page. It stores a set of stats as a `Map<StatType, String>` where `StatType` defines the type of each stat (e.g., NAME, DAMAGE, RANGE, TEXTURE_PATH, LORE).

* `getStats()`: Returns the map of stat types and values.
* `StatType` enum: Includes all possible stat categories relevant for decks, such as NAME, DAMAGE, RANGE, COOLDOWN, PROJECTILE_SPEED, PROJECTILE_LIFE, METAL_SCRAP_COST, TITANIUM_CORE_COST, NEUROCHIP_COST, LORE, TEXTURE_PATH, SOUND, LOCKED.

---

## `TowerBookDeckComponent`

A subclass of `DeckComponent` for tower cards. Stores information including:

* Base damage, range, cooldown
* Projectile speed and lifespan
* Resource costs (metal scrap, titanium core, neurochip)
* Lore and image path
* Lock status

The constructor automatically creates a structured stat map for display in the UI.

---

## `EnemyBookDeckComponent`

A subclass of `DeckComponent` for enemy cards. Stores:

* Name, health, damage, speed
* Traits and role
* Rewards such as currency and points
* Weaknesses and resistances
* Lore and image path
* Lock status

Used to populate the enemy book page with detailed enemy information.

---

## `CurrencyBookDeckComponent`

A subclass of `DeckComponent` for currency cards. Stores:

* Name of the currency
* Lore and description
* Icon image path
* Sound path associated with collection

Displays currency-related information for the player and links to the currency collection system.

---

## StatTypes

In the Deck System, each `DeckComponent` stores its data as a map of **StatType → String**. `StatType` is an enumeration that represents the type of information a card holds, ensuring consistent rendering across towers, enemies, and currencies.

Common StatTypes include:

* **NAME** – The name of the tower, enemy, or currency.
* **LORE** – Descriptive text or backstory.
* **TEXTURE_PATH** – Path to the image used for the card or icon.
* **LOCKED** – Indicates whether the card is currently unlocked or locked.
* **DAMAGE** – Attack damage for towers or enemies.
* **RANGE** – Attack range for towers.
* **COOLDOWN** – Time between attacks for towers.
* **PROJECTILE_SPEED** – Speed of the tower’s projectile.
* **PROJECTILE_LIFE** – Lifetime of a projectile.
* **HEALTH** – Enemy health points.
* **SPEED** – Enemy movement speed.
* **TRAITS** – Special characteristics or abilities.
* **ROLE** – Combat role of an enemy.
* **CURRENCY** – Currency dropped by an enemy.
* **POINTS** – Score points awarded for defeating an enemy.
* **WEAKNESS** – Damage types the enemy is vulnerable to.
* **RESISTANCE** – Damage types the enemy resists.
* **METAL_SCRAP_COST / TITANIUM_CORE_COST / NEUROCHIP_COST** – Resource costs for towers.
* **SOUND** – Sound associated with a currency card.

StatTypes allow the Deck System to **standardize information** across different card types, making it easy to render, interact with, and update cards in the UI. Every `DeckComponent` defines which stat types it supports, and the UI uses this to display the card correctly.

---

# Design Process

* **Factory-Like Initialization** → Deck components are instantiated from config files for towers, enemies, and currencies.
* **Observer Pattern** → UI reacts to deck selection via event triggers, decoupling the display from data sources.
* **Component Pattern (ECS)** → Decks are implemented as components attached to entities, allowing flexible composition.
* **MVC Separation** → Data (DeckComponent) and rendering (BookDisplay) are separated to maintain clean code structure.

---

# Example Deck Types

## Tower Deck Example

* Name: BONE TOWER
* Damage: 20
* Range: 3.5
* Cooldown: 1.2s
* Projectile speed: 5
* Resource costs: Metal Scrap 100, Titanium Core 5, Neurochip 1
* Lore: “An ancient tower forged from skeletal remains...”
* Locked: false

## Enemy Deck Example

* Name: GRUNT ENEMY
* Health: 50
* Damage: 10
* Speed: 2.5
* Role: Melee
* Weakness: Fire
* Resistance: Physical
* Lore: “Small but aggressive units that attack in swarms.”

## Currency Deck Example

* Name: METAL SCRAP
* Lore: “A basic resource scavenged from the battlefield.”
* Image: `/images/currency/metal_scrap.png`
* Sound: `/sounds/collect_metal.mp3`

---

# UML Diagram

Insert UML here

* `DeckComponent`: Base class for all deck cards.
* `TowerBookDeckComponent`, `EnemyBookDeckComponent`, `CurrencyBookDeckComponent`: Specialized deck types.
* `BookDisplay`: Renders all deck cards and manages UI interactions.

---

# Test Plan

* Verify that each deck type loads correctly from config files.
* Check that `BookDisplay` updates the right panel when a deck button is clicked.
* Ensure lore text is trimmed correctly based on deck type.
* Confirm that locked decks show the correct locked image and cannot be selected.
* Validate that tower, enemy, and currency stats are correctly displayed and formatted.
* Test responsiveness on different screen resolutions.
