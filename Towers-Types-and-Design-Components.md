# Introduction
The TowerFactory class is responsible for creating tower entities in the game. It acts as a centralized factory where all tower definitions are loaded from configuration and constructed with the required components.

# Key Features
- Placement: Ability to Buy towers from the hotbar(store) and place onto a desired location on the map
- Targetting and Attack: If an enemy walks into the range of a tower, it will start taking damge based on the towers stats
- Stats: Each tower has a specific stat: range, damage, cooldown
- Size: Each tower will have a size which will  

# Usage
## Tower Creation
The TowerFactory class is responsible for creating different types of towers (Bone, Dino, Cavemen). Each tower is built by attaching the following components:

TowerComponent("bone", 2, 2)
- Identifies this entity as a Bone Tower.
- Defines its grid size (2x2 tiles) for placement logic.
- Manages special features like linking the rotating head.

TowerCostComponent(costMap)
- Stores the resource cost to build the tower.
- In this case, it uses a Map<CurrencyType, Integer>, so towers can support multiple resource types (e.g., METAL_SCRAP, WOOD).
- The selected currency is stored for purchase validation.

TowerStatsComponent(...)
- Holds combat stats of the tower:
- Damage (how much it hits for)
- Range (attack radius)
- Cooldown (time between shots)
- ProjectileSpeed (how fast projectiles travel)
- ProjectileLife (how long projectiles exist before despawning)
- ProjectileTexture (sprite used for the projectile).

TextureRenderComponent("images/towers/rock1.png")
- Renders the base/body texture of the tower (the stationary part that sits on the ground).

```java
public static Entity createBoneTower(CurrencyType currencyType) {
        TowerConfig.TowerStats stats = towers.boneTower;

        Map<CurrencyType, Integer> costMap = new HashMap<>();
        costMap.put(currencyType, stats.metalScrapCost); // wrap cost in a map

        Entity base = new Entity()
                .addComponent(new TowerComponent("bone", 2, 2))
                .addComponent(new TowerCostComponent(costMap)) // pass map
                .addComponent(new TowerStatsComponent(1, stats.damage, stats.range, stats.cooldown,
                        stats.projectileSpeed, stats.projectileLife, stats.projectileTexture))
                .addComponent(new TextureRenderComponent("images/towers/rock1.png"));

        base.getComponent(TowerComponent.class).setSelectedPurchaseCurrency(currencyType);

        RotatingTextureRenderComponent headRender = new RotatingTextureRenderComponent("images/bone.png");
        Entity head = new Entity().addComponent(headRender);

        base.getComponent(TowerComponent.class)
                .withHead(head, headRender, new Vector2(0f, 0f), 0.01f);

        return base;
    }
```

## Tower Attacking
Attacking logic is implemented in TowerComponent. Each frame, the tower updates its attack timer based on delta time. When the cooldown is finished, the tower searches for the first valid enemy in range. A valid enemy is an entity that has a CombatStatsComponent, is not a projectile, and belongs to the NPC physics layer. If an enemy is found, the tower rotates its head (if present) to face the target and fires a projectile using the ProjectileFactory. The projectile’s speed, lifetime, texture, and damage are defined by the tower’s TowerStatsComponent. After firing, the attack timer is reset. Towers fire at one enemy per update cycle, ensuring controlled attack timing.

***

## Tower Placement 
Tower placement is handled by SimplePlacementController with MapHighlighter providing visual feedback to the player.

1. Arming a Tower
- Tower type selection is done using game events (startPlacement[towername]).
- The controller makes a ghost tower (TowerFactory) that serves as the tower preview. The ghost tower does not exist (is not functional to attack).
- Placement mode is activated and the system waits until the mouse button is pressed before anchoring the tower.

2. Mouse Tracking and Snapping
- The mouse position is converted from screen space to world space by the game camera.
- The tower is snapped to the underlying terrain grid by the tile system.
- The system checks whether the snapped position lies within bounds, i.e., does not exceed the map size.

3. Validity Checks
Several conditions are checked prior to placing the tower:
- Path Restrictions – Towers cannot be placed on fixed paths (FIXED_PATH) utilized by enemy units.
- Overlap Check – Avoids the tower crashing into other already placed towers on the map.
- Player Currency – Checks whether the player has enough chosen currency to buy the tower.

4. Placing the Tower
At the time of the player click and after all the checks for validity:
- A new tower object is created from the TowerFactory.
- The tower gets dropped on the snapped tile.
- If the new tower is a rotating head, the head entity is set correctly.
- The new head and tower are registered in the entity service so they exist in-game.
- Placement mode is disabled, and the ghost tower is removed.

5. Cancelling Placement
- The player can always cancel placement, which kills the ghost tower and removes placement flags by clicking the tower icon in the hotbar again.

## Tower Upgrades
- This functionality is implemented in TowerUpgradeMenu and has 3 buttons each with a different cost and allowing you to increase the damage, range or speed of the selected tower.


# Tower Types

### **Bone Tower**  
The Bone Tower is a sturdy, reliable defender made from ancient fossilized bones. It may not be the strongest, but its steady damage and decent range make it perfect for holding choke points and supporting other towers. Its projectiles are jagged bones hurled with deadly precision at approaching enemies.
- **Damage:** 5  
- **Range:** 3.0 units  
- **Cooldown:** 1.0 seconds  
- **Projectile Speed:** 2.0 units/sec
- **Projectile Life:** range / speed
- **Metal Scrap Cost:** 500
- **Role & Traits:** Balanced all-rounder; dependable early-game tower.  
**Lore:** Crafted by ancient tribes, Bone Towers channel the primal energy of the land. Their flying bone projectiles carry the spirits of long-dead guardians, sending a chilling warning to any who dare approach.

<img width="300" height="300" alt="bone_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/base-tower-entity/source/core/assets/images/bone.png" />

---

### **Dino Tower**  
The Dino Tower channels the raw power of prehistoric predators. Its short range forces it to fight up close, but its fiery projectiles can take down even the toughest enemies in seconds. This tower is perfect for high-risk, high-reward positions where enemies cluster together.

- **Damage:** 8  
- **Range:** 2.0 units  
- **Cooldown:** 0.8 seconds  
- **Projectile Speed:** 2.0 units/sec
- **Projectile Life:** range / speed
- **Metal Scrap Cost:** 1000
- **Role & Traits:** Close-range powerhouse; ideal for taking down tough enemies quickly. 
**Lore:** Forged from the bones and scales of ancient beasts, Dino Towers launch fireballs that scorch everything in their path. Their ferocious roars echo across the battlefield, intimidating foes before they even reach your defenses.

<img width="300" height="300" alt="dino_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/base-tower-entity/source/core/assets/images/dino.png" />

---

### **Cavemen Tower**  
The Cavemen Tower is a long-range sniper manned by resourceful hunters. Though its damage is modest, it picks off enemies from a distance using firearms scavenged from fallen AI bots. It excels at softening enemies before they reach the front lines.

- **Damage:** 3  
- **Range:** 5.0 units  
- **Cooldown:** 0.8 seconds  
- **Projectile Speed:** 2.0 units/sec
- **Projectile Life:** range / speed
- **Metal Scrap Cost:** 750
- **Role & Traits:** Sniper/support; excellent for controlling wide areas and picking off enemies early.
**Lore:** Cavemen Towers are staffed by expert marksmen armed with guns salvaged from defeated AI bots. With sharp eyes and steady hands, they make sure nothing slips through their sights.

<img width="300" height="300" alt="cavemen_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/base-tower-entity/source/core/assets/images/cavemen.png" />

# UML Diagram
<img width="1228" height="1134" alt="image" src="https://github.com/user-attachments/assets/7f902519-4735-4921-be85-04f932ee5b21" />

***