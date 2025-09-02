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

# Advanced Tower Strategies

Towers work best in combination. Consider these tactics:
* Bone + Dino combo: Bone towers hold the line while dino towers deliver heavy blows to tough enemies.
* Cavemen support: Place cavemen towers behind frontlines to weaken enemies before they reach your main defenses.
* Layered defense: Use overlapping ranges to create kill zones and maximize damage output.

***

# Test Plan
## Sprint 1

### Core Tower Features
- Implement base Tower entity in ECS (`entities` folder) by **Aug. 26**
- Add `TowerStatsComponent` for configurable stats by **Aug. 26**
- Implement tower states: idle, targeting, attacking by **Aug. 26**
- Add base tower stats: Damage, Range, Attack Speed, Cost, Upgrade potential by **Aug. 28**
- Implement tower placement logic (valid zones, cannot block robot paths, requires currency) by **Aug. 30**
- Develop targeting & attacking system:  
  - Towers detect enemies within range  
  - Target closest enemy  
  - Attack periodically based on attack speed  
  - Apply damage to robot health component  
  - Implement attack cooldown + firing system by **Aug. 29 - Sep. 1**

### Dependencies
- Valid map spots for placement
- Robot entities with health system
- Currency system for buying/upgrading towers

### Milestones
- Create Tower entity in ECS (**Aug. 26**)
- Add TowerStatsComponent (**Aug. 26**)
- Implement tower states (**Aug. 26**)
- Implement targeting logic (**Aug. 28**)
- Add attack cooldown + firing system (**Aug. 29**)
- Apply damage to robot health component (**Aug. 29**)
- Add tower placement logic (**Aug. 30**)