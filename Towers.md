# Introduction
The TowerFactory class contains functions for creating different tower with different components, in this document we will go over the creation and behaviour of all towers.

# Key Features
- Placement: Ability to Buy towers from the hotbar(store) and place onto a desired location on the map
- Targetting and Attack: If an enemy walks into the range of a tower, it will start taking damge based on the towers stats
- Stats: Each tower has a specific stat: range, damage, cooldown
- Size: Each tower will have a size which will  

# Usage
## Tower Creation
The TowerFactory class is responsible for creating different types of towers (Bone, Dino, Cavemen).
- Each tower is built by attaching the following components:
- TowerComponent → Defines the tower’s type and tile size (e.g. 2x2).
- TowerStatsComponent → Stores the tower’s combat stats: damage, range, and cooldown.
- TowerCostComponent → Defines the resource cost to build the tower.
- TextureRenderComponent → Handles the tower’s sprite/texture on the screen.
```java
public static Entity createBoneTower() {
    TowerConfig.TowerStats stats = towers.boneTower;
    return new Entity()
            .addComponent(new TowerComponent("bone", 2, 2))
            .addComponent(new TowerCostComponent(CurrencyComponent.CurrencyType.METAL_SCRAP, stats.cost))
            .addComponent(new TowerStatsComponent(1, stats.damage, stats.range, stats.cooldown))
            .addComponent(new TextureRenderComponent("images/bone.png"));
}
```
## Tower Attacking
Attack Logic is implemented in TowerComponent. Every frame, a tower checks if its attack cooldown is ready. If so, it searches for the nearest enemy within range. When an enemy is found, the tower deals damage to it and resets its cooldown(given it has a CombatStatsComponent). Towers only attack one enemy per update cycle.
```java
public void update() {
        TowerStatsComponent stats = entity.getComponent(TowerStatsComponent.class);
        if (stats == null) return;

        float delta = 1/60f; // or pass in the real delta time
        stats.updateAttackTimer(delta);

        if (!stats.canAttack()) return;

        // Iterate over all entities
        for (Entity other : ServiceLocator.getEntityService().getEntitiesCopy()) {
            if (other == entity) continue;

            // Only attack entities that have CombatStatsComponent
            CombatStatsComponent targetStats = other.getComponent(CombatStatsComponent.class);
            if (targetStats == null) continue;

            Vector2 direction = other.getCenterPosition().cpy().sub(entity.getCenterPosition());
            if (direction.len() <= stats.getRange()) {
                targetStats.hit(
                    new CombatStatsComponent(0, (int) stats.getDamage(), DamageTypeConfig.None, DamageTypeConfig.None)
                );
                stats.resetAttackTimer();
                break; // attack one target per update
            }
        }
    }
```

## Tower Placement 
The SimplePlacementController manages placing towers on the map. When a tower type is selected, a ghost preview appears and snaps to tiles.

Placement checks include:
- Inside the map bounds.
- No overlap with other towers.
- Clicking finalizes the placement, turning the ghost into a real tower.
- Cancelling or invalid placement removes the ghost and resets the system.
```java
public void update() {
        if (camera == null) findWorldCamera();
        if (!placementActive || camera == null || ghostTower == null) return;

        if (needRelease) {
            if (!Gdx.input.isButtonPressed(Input.Buttons.LEFT)) needRelease = false;
            return;
        }

        // Mouse world position
        Vector3 mousePos3D = new Vector3(Gdx.input.getX(), Gdx.input.getY(), 0f);
        camera.unproject(mousePos3D);
        Vector2 mouseWorld = new Vector2(mousePos3D.x, mousePos3D.y);

        TerrainComponent terrain = findTerrain();

        // Tower size (width x height in tiles)
        int towerWidth = 2;
        int towerHeight = 2;

        Vector2 snapPos = mouseWorld;
        boolean inBounds = true;

        if (terrain != null) {
            float tileSize = terrain.getTileSize();
            GridPoint2 tile = new GridPoint2(
                    (int) (mouseWorld.x / tileSize),
                    (int) (mouseWorld.y / tileSize)
            );

            GridPoint2 mapBounds = terrain.getMapBounds(0);

            // Ensure the tower stays within map bounds
            if (tile.x < 0 || tile.y < 0
                    || tile.x + towerWidth > mapBounds.x
                    || tile.y + towerHeight > mapBounds.y) {
                inBounds = false;
            } else {
                snapPos = terrain.tileToWorldPosition(tile.x, tile.y);
            }
        } else {
            return;
        }

        ghostTower.setPosition(snapPos);

        if (Gdx.input.isButtonPressed(Input.Buttons.LEFT)) {
            // Prevent placement if out of bounds
            if (!inBounds) {
                System.out.println(">>> blocked: cannot place " + pendingType + " outside map bounds");
                return;
            }
            if (!isPositionFree(snapPos, towerWidth, towerHeight, terrain)) {
                System.out.println(">>> blocked: cannot place " + pendingType + " at " + snapPos);
                return;
            }

            Entity newTower;
            if ("dino".equalsIgnoreCase(pendingType)) {
                newTower = TowerFactory.createDinoTower();
            } else if ("cavemen".equalsIgnoreCase(pendingType)) {
                newTower = TowerFactory.createCavemenTower();
            } else {
                newTower = TowerFactory.createBoneTower();
            }

            newTower.setPosition(snapPos);
            ServiceLocator.getEntityService().register(newTower);
            System.out.println(">>> placed " + pendingType + " at " + snapPos);

            ghostTower = null;
            placementActive = false;
        }
    }
```

# Tower Types

### **Bone Tower**  
The bone tower is a sturdy, primitive defense built from fossilized remains. Its reliable construction and moderate firepower make it a staple for early-game defense. While not the strongest, its balanced stats allow it to hold the line against most basic threats.

- **Damage:** 5  
- **Range:** 3.0 units  
- **Cooldown:** 1.0 seconds  
- **Role & Traits:** All-rounder with no special traits, ideal for covering choke points and supporting other towers.  
**Lore:** Crafted by ancient tribes, bone towers channel the primal energy of the land. Their eerie silhouettes serve as a warning to would-be invaders, and their projectiles are said to carry the spirits of long-dead guardians.

<img width="300" height="300" alt="bone_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/base-tower-entity/source/core/assets/images/bone.png" />

---

### **Dino Tower**  
The dino tower is a ferocious, high-damage structure inspired by prehistoric predators. Its short range is offset by its powerful attacks, making it perfect for close-quarters defense and eliminating tough enemies quickly.

- **Damage:** 8  
- **Range:** 2.0 units  
- **Cooldown:** 0.8 seconds  
- **Role & Traits:** Frontline brawler with high burst damage and short range, best placed near enemy entry points or alongside slower towers.  
**Lore:** Built from the bones and scales of ancient beasts, dino towers channel the raw power of the past. Their roars echo across the battlefield, striking fear into the hearts of enemies.

<img width="300" height="300" alt="dino_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/base-tower-entity/source/core/assets/images/dino.png" />

---

### **Cavemen Tower**  
The cavemen tower is a long-range support structure, manned by skilled hunters. While its damage output is lower, its extended range allows it to pick off enemies before they reach your main defenses.

- **Damage:** 3  
- **Range:** 5.0 units  
- **Cooldown:** 0.8 seconds  
- **Role & Traits:** Sniper/support with long range and low damage, ideal for softening up enemies and covering wide areas.  
**Lore:** Cavemen towers are staffed by expert marksmen, using primitive but effective weapons. Their keen eyes and steady hands ensure that no enemy escapes their watchful gaze.

<img width="300" height="300" alt="cavemen_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/base-tower-entity/source/core/assets/images/cavemen.png" />

***

# Test Plan
## **Sprint 1**

### Core Tower Features

1. **Base Tower Entity**
   - Test: Verify that the base tower entity is created in the ECS and appears in the game.
   - Method: Unit test (entity creation), visual check (in-game).

2. **TowerStatsComponent**
   - Test: Ensure towers have correct stats (damage, range, attack speed, cost, upgrade potential).
   - Method: Unit test (stats values match `tower.json`).

3. **Tower States (Idle, Targeting, Attacking)**
   - Test: Confirm towers switch between idle, targeting, and attacking states as expected.
   - Method: Unit test (state transitions), visual check (attack animation).

4. **Tower Placement Logic**
   - Test: Towers can only be placed in valid zones, do not block robot paths, and require currency.
   - Method: Integration test (placement rules), unit test (currency deduction), visual check.

5. **Targeting & Attacking System**
   - Test: Towers detect enemies within range, target the closest enemy, attack periodically, and apply damage.
   - Method: Unit test (target selection, attack timing, damage application), integration test (enemy health reduction), visual check.

6. **Attack Cooldown & Firing System**
   - Test: Towers respect attack cooldown and only fire when ready.
   - Method: Unit test (cooldown logic), visual check (attack rate).

# UML Diagram
<img width="1228" height="1134" alt="image" src="https://github.com/user-attachments/assets/7f902519-4735-4921-be85-04f932ee5b21" />

### Dependencies
- Valid map spots for placement (integration test with map system)
- Robot entities with health system (integration test with enemy system)
- Currency system for buying/upgrading towers (unit/integration test)

### Milestones
- All features above must pass their respective tests by the milestone dates.
***

***
