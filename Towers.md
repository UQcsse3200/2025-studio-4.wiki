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

### Dependencies
- Valid map spots for placement (integration test with map system)
- Robot entities with health system (integration test with enemy system)
- Currency system for buying/upgrading towers (unit/integration test)

### Milestones
- All features above must pass their respective tests by the milestone dates.
***

***
