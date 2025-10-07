# Description

The **Deck System** introduces a flexible way to display and manage detailed information about towers, enemies, and currencies within the game. It leverages ECS-based design, with components representing individual cards (`DeckComponent` subclasses), display rendering (`BookDisplay`, `DeckDisplay`), and interactive UI logic. Each deck presents information such as stats, lore, images, and resource costs in a structured and visually consistent way.

Three main types of decks exist:

* **Tower Decks**: Present tower stats, projectile info, resource costs, and lore.
* **Enemy Decks**: Show enemy health, damage, speed, traits, role, and background lore.
* **Currency Decks**: Display collectible resources, lore, icons, and associated sounds.

The Deck System uses an **event-driven architecture** to update the UI when the player selects a card, keeping the display synchronized with underlying data.

<html>
<body>
<hr>
<h2>How It Works in Game</h2>
<p>The <strong>Deck System</strong> is integrated into gameplay and the UI, allowing real-time inspection of towers, enemies, and currencies.</p>
<h3>In-Game Interaction</h3>
<ul>
<li>
<p>When the player <strong>clicks on a tower or enemy</strong> during gameplay, the corresponding <strong>deck information</strong> (stats, lore, image, etc.) appears on the <strong>right-hand panel</strong> of the screen.</p>
</li>
<li>
<p>This helps players understand each unit’s strengths, weaknesses, and stats for better decision-making during battles.</p>
</li>
<li>
<p>Clicking on <strong>empty areas of the map</strong> or <strong>UI background</strong> hides the currently displayed deck, returning the view to normal gameplay.</p>
</li>
</ul>
<p>This creates a smooth and interactive connection between in-game entities and their underlying data.</p>
<hr>

<html>
<body>

<h2>Dynamic Deck Rendering (<code inline="">DeckDisplay</code>)</h2>
<p>The <code inline="">DeckDisplay</code> dynamically renders the in-game UI from each deck’s <code inline="">Map&lt;StatType, String&gt;</code>.<br>
It provides a flexible and data-driven way to display tower or enemy stats without hardcoding UI elements.</p>
<p>When a tower or enemy is selected:</p>
<ol>
<li>
<p><code inline="">DeckDisplay</code> retrieves the deck’s stat map via <code inline="">getStats()</code>.</p>
</li>
<li>
<p>It <strong>loops through all entries</strong> in the map.</p>
</li>
<li>
<p>For each entry, it creates the appropriate <strong>UI element</strong>:</p>
<ul>
<li>
<p>An image for <code inline="">TEXTURE_PATH</code></p>
</li>
<li>
<p>A large title label for <code inline="">NAME</code></p>
</li>
<li>
<p>Icon and value labels for numeric stats (e.g., <code inline="">DAMAGE</code>, <code inline="">RANGE</code>, <code inline="">HEALTH</code>, <code inline="">SPEED</code>)</p>
</li>
</ul>
</li>
<li>
<p>The UI layout <strong>adapts automatically</strong> when new <code inline="">StatType</code>s are added — no additional rendering code is needed.</p>
</li>
</ol>
<p>This makes the system <strong>fully data-driven</strong>: whenever a new stat type is added to a deck or JSON config, it’s automatically displayed in the game’s UI.</p>
<hr>
<h3>Usage Summary</h3>

Action | Result
-- | --
Click on a tower or enemy in-game | Displays its deck with name, image, and stats on the right panel
Click on empty space | Hides the currently displayed deck
Update an entity’s stats | Deck refreshes automatically
Add new stat type in config | Instantly rendered by DeckDisplay through map-based rendering

</body></html><!--EndFragment-->
</body>
</html>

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

<img width="128" height="128" alt="sword" src="https://github.com/user-attachments/assets/7fe34aaf-388d-450d-9d77-2ca3da29abc4" />

* **DAMAGE** – Attack damage for towers or enemies.

<img width="128" height="128" alt="bullseye_target" src="https://github.com/user-attachments/assets/337013ff-b379-4bd2-a866-0e05643d6443" />

* **RANGE** – Attack range for towers.

<img width="128" height="128" alt="hourglass" src="https://github.com/user-attachments/assets/7fcc4694-c0bb-4c96-9ce7-36cf15348165" />

* **COOLDOWN** – Time between attacks for towers.

<img width="128" height="128" alt="arrow" src="https://github.com/user-attachments/assets/f6b072fc-9ce4-461d-908a-ff48b5177a94" />

* **PROJECTILE_SPEED** – Speed of the tower’s projectile.
* **PROJECTILE_LIFE** – Lifetime of a projectile.

<img width="128" height="128" alt="heart" src="https://github.com/user-attachments/assets/2765dc77-c53a-48cf-a536-2eafaa7d4956" />

* **HEALTH** – Enemy health points.

<img width="128" height="128" alt="shoe" src="https://github.com/user-attachments/assets/672f2a2b-94dd-429d-88b7-c9bcf873d9fa" />

* **SPEED** – Enemy movement speed.
* **TRAITS** – Special characteristics or abilities.
* **ROLE** – Combat role of an enemy.
* **CURRENCY** – Currency dropped by an enemy.
* **POINTS** – Score points awarded for defeating an enemy.

<img width="128" height="128" alt="cracked_skull" src="https://github.com/user-attachments/assets/b2629f61-5aa1-49b6-8963-ac097a1cb3f9" />

* **WEAKNESS** – Damage types the enemy is vulnerable to.

<img width="128" height="128" alt="shield" src="https://github.com/user-attachments/assets/9efbe149-2a6f-48ba-af5f-8bbac2edde6e" />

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

<img width="1038" height="799" alt="deck-uml" src="https://github.com/user-attachments/assets/a0aa4c05-8ca8-4965-ab0c-f78c09b7b27b" />

* `DeckComponent`: Base class for all deck cards.
* `TowerBookDeckComponent`, `EnemyBookDeckComponent`, `CurrencyBookDeckComponent`: Specialized deck types.
* `BookDisplay`: Renders all deck cards and manages UI interactions.
