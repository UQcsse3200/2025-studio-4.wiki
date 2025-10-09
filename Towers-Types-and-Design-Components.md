# Introduction
The TowerFactory class is responsible for creating tower entities in the game. It acts as a centralized factory where all tower definitions are loaded from configuration and constructed with the required components.

# Key Features
- Placement: Ability to Buy towers from the hotbar(store) and place onto a desired location on the map
- Targetting and Attack: If an enemy walks into the range of a tower, it will start taking damge based on the towers stats
- Stats: Each tower has a specific stat: range, damage, cooldown, cost, projectile speed, projectile life
- Size: Each tower will have a size (number of tiles it takes up)
- Upgrades: There are 3 upgrade paths for a tower, one for the damage, one for the attack speed and one for the range


# Usage
## Tower Creation
The TowerFactory class is responsible for creating different types of towers (Bone, Dino, Cavemen). Each tower is built by attaching the following components:

TowerComponent("bone", 2, 2)
- Identifies this entity as a Bone Tower.
- Defines its grid size (2x2 tiles) for placement logic.
- Manages special features like linking the rotating head.

TowerCostComponent(costMap)
- Stores the resource cost to build the tower.
- In this case, it uses a Map<CurrencyType, Integer>, so towers can support multiple resource types (e.g., METAL_SCRAP, TITANIUM).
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
Attacking logic is implemented in TowerComponent. Each frame, the tower updates its attack timer based on delta time. 
```java
float dt = Gdx.graphics != null ? Gdx.graphics.getDeltaTime() : (1f / 60f);
stats.updateAttackTimer(dt);
```
When the cooldown is finished, the tower searches for the first valid enemy in range. 
```java
if (stats.canAttack()) { // cooldown finished
    Vector2 myCenter = entity.getCenterPosition();
    Entity target = null;
    float range = stats.getRange();

    for (Entity other : ServiceLocator.getEntityService().getEntitiesCopy()) {
        if (other == entity || !isEnemyTarget(other)) continue;

        CombatStatsComponent targetStats = other.getComponent(CombatStatsComponent.class);
        if (targetStats == null) continue;

        Vector2 toOther = other.getCenterPosition().cpy().sub(myCenter);
        if (toOther.len() <= range) {
            target = other;
            break; // first valid enemy found
        }
    }
```

A valid enemy is an entity that has a CombatStatsComponent, is not a projectile, and belongs to the NPC physics layer. 
```java
private static boolean isEnemyTarget(Entity e) {
    if (e.getComponent(ProjectileComponent.class) != null) return false;
    if (e.getComponent(CombatStatsComponent.class) == null) return false;

    HitboxComponent hb = e.getComponent(HitboxComponent.class);
    if (hb == null || hb.getFixture() == null || hb.getFixture().getFilterData() == null) return false;
    short cat = hb.getFixture().getFilterData().categoryBits;
    return PhysicsLayer.contains(PhysicsLayer.NPC, cat);
}
```


If an enemy is found, the tower rotates its head (if present) to face the target and fires a projectile using the ProjectileFactory. The projectile’s speed, lifetime, texture, and damage are defined by the tower’s TowerStatsComponent. 
```java
Vector2 dir = target.getCenterPosition().cpy().sub(myCenter);
if (!dir.isZero(0.0001f)) {
    dir.nor(); // normalize direction

    if (headRenderer != null) {
        headRenderer.setRotation(dir.angleDeg());
    }
```
```java
float towerRange = stats.getRange();
float baseProjectileSpeed = stats.getProjectileSpeed() != 0f ? stats.getProjectileSpeed() : 400f;
float speed = baseProjectileSpeed;
float life = towerRange / speed; // projectile lifetime

String tex = stats.getProjectileTexture() != null ? stats.getProjectileTexture() : "images/bullet.png";
int damage = (int) stats.getDamage();

Entity bullet = ProjectileFactory.createBullet(tex, myCenter, dir.x * speed, dir.y * speed, life, damage);
var es = ServiceLocator.getEntityService();
if (es != null) {
    Gdx.app.postRunnable(() -> es.register(bullet));
}
```

After firing, the attack timer is reset. Towers fire at one enemy per update cycle, ensuring controlled attack timing.
```java
stats.resetAttackTimer();
```

## Tower Placement 
Tower placement is handled by SimplePlacementController with MapHighlighter providing visual feedback to the player.

1. Arming a Tower
- Tower type selection is done using game events (startPlacement[towername]).
- The controller makes a ghost tower (TowerFactory) that serves as the tower preview. The ghost tower does not exist (is not functional to attack).
- Placement mode is activated and the system waits until the mouse button is pressed before anchoring the tower.
```java
@Override
public void create() {
    entity.getEvents().addListener("startPlacementBone", this::armBone);
    entity.getEvents().addListener("startPlacementDino", this::armDino);
    entity.getEvents().addListener("startPlacementCavemen", this::armCavemen);
}
private void armBone() { startPlacement("bone"); }
private void armDino() { startPlacement("dino"); }
private void armCavemen() { startPlacement("cavemen"); }

private void startPlacement(String type) {
    pendingType = type;
    placementActive = true;
    needRelease = true;
    selectedCurrencyType = CurrencyType.METAL_SCRAP;

    if ("dino".equalsIgnoreCase(type)) ghostTower = TowerFactory.createDinoTower(selectedCurrencyType);
    else if ("cavemen".equalsIgnoreCase(type)) ghostTower = TowerFactory.createCavemenTower(selectedCurrencyType);
    else ghostTower = TowerFactory.createBoneTower(selectedCurrencyType);

    TowerComponent tc = ghostTower.getComponent(TowerComponent.class);
    if (tc != null) tc.setActive(false); // ghost tower does not attack
    ServiceLocator.getEntityService().register(ghostTower);
}
```

2. Mouse Tracking and Snapping
- The mouse position is converted from screen space to world space by the game camera.
- The tower is snapped to the underlying terrain grid by the tile system.
- The system checks whether the snapped position lies within bounds, i.e., does not exceed the map size.
```java
Vector3 mousePos3D = new Vector3(Gdx.input.getX(), Gdx.input.getY(), 0f);
camera.unproject(mousePos3D);
Vector2 mouseWorld = new Vector2(mousePos3D.x, mousePos3D.y);

TerrainComponent terrain = findTerrain();
GridPoint2 tile = new GridPoint2((int)(mouseWorld.x / terrain.getTileSize()), (int)(mouseWorld.y / terrain.getTileSize()));

GridPoint2 mapBounds = terrain.getMapBounds(0);
if (tile.x < 0 || tile.y < 0 || tile.x + towerWidth > mapBounds.x || tile.y + towerHeight > mapBounds.y) {
    inBounds = false;
} else {
    snapPos = terrain.tileToWorldPosition(tile.x, tile.y);
}
ghostTower.setPosition(snapPos);
```


3. Validity Checks
Several conditions are checked prior to placing the tower:
- Path Restrictions – Towers cannot be placed on fixed paths (FIXED_PATH) utilized by enemy units.
```java
if (isTowerOnPath(tile, towerWidth, towerHeight)) return; // prevents placing on FIXED_PATH
```

```java
private boolean isTowerOnPath(GridPoint2 tile, int towerWidth, int towerHeight) { ... }
private boolean isOnPath(GridPoint2 tile) { ... }
```
- Overlap Check – Avoids the tower crashing into other already placed towers on the map.
```java
if (!isPositionFree(snapPos, towerWidth, towerHeight, terrain)) return;
```

```java
private boolean isPositionFree(Vector2 candidate, int towerWidth, int towerHeight, TerrainComponent terrain) { ... }
```

- Player Currency – Checks whether the player has enough chosen currency to buy the tower.
```java
Entity player = findPlayerEntity();
CurrencyManagerComponent currencyManager = player.getComponent(CurrencyManagerComponent.class);
TowerCostComponent costComponent = newTower.getComponent(TowerCostComponent.class);
int cost = costComponent.getCostForCurrency(selectedCurrencyType);
if (!currencyManager.canAffordAndSpendSingleCurrency(selectedCurrencyType, cost)) return;
```

4. Placing the Tower
At the time of the player click and after all the checks for validity:
- A new tower object is created from the TowerFactory.
- The tower gets dropped on the snapped tile.
- If the new tower is a rotating head, the head entity is set correctly.
- The new head and tower are registered in the entity service so they exist in-game.
- Placement mode is disabled, and the ghost tower is removed.
```java
if (ghostTower != null) { ghostTower.dispose(); ghostTower = null; }

newTower.setPosition(snapPos);
TowerComponent tc = newTower.getComponent(TowerComponent.class);
if (tc != null && tc.hasHead()) {
    tc.getHeadEntity().setPosition(snapPos.x, snapPos.y - 0.01f);
}

ServiceLocator.getEntityService().register(newTower);
if (tc != null && tc.hasHead()) {
    ServiceLocator.getEntityService().register(tc.getHeadEntity());
}
placementActive = false;

```


5. Cancelling Placement
- The player can always cancel placement, which kills the ghost tower and removes placement flags by clicking the tower icon in the hotbar again.
```java
public void cancelPlacement() {
    if (ghostTower != null) { ghostTower.dispose(); ghostTower = null; }
    placementActive = false;
    needRelease = false;
    System.out.println(">>> placement OFF");
}
```

## Tower Upgrades
- This functionality is implemented in TowerUpgradeMenu and has 3 buttons each with a different cost and allowing you to increase the damage, range or speed of the selected tower.


# Tower Types

### **Bone Tower**  
<img width="300" height="300" alt="bone_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/9e622e891b7fdfbbbf61f84f1d309dd24ae356db/source/core/assets/images/bone.png" />

The Bone Tower is a sturdy, reliable defender made from ancient fossilized bones. It may not be the strongest, but its steady damage and decent range make it perfect for holding choke points and supporting other towers. Its projectiles are jagged bones hurled with deadly precision at approaching enemies.
- **Damage:** 5  
- **Range:** 3.0 units  
- **Cooldown:** 1.0 seconds  
- **Projectile Speed:** 2.0 units/sec
- **Projectile Life:** range / speed
- **Metal Scrap Cost:** 500
- **Role & Traits:** Balanced all-rounder; dependable early-game tower.  
**Lore:** Crafted by ancient tribes, Bone Towers channel the primal energy of the land. Their flying bone projectiles carry the spirits of long-dead guardians, sending a chilling warning to any who dare approach.

---

### **Dino Tower**  
<img width="300" height="300" alt="bone_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/9e622e891b7fdfbbbf61f84f1d309dd24ae356db/source/core/assets/images/dino.png" />

The Dino Tower channels the raw power of prehistoric predators. Its short range forces it to fight up close, but its fiery projectiles can take down even the toughest enemies in seconds. This tower is perfect for high-risk, high-reward positions where enemies cluster together.

- **Damage:** 8  
- **Range:** 2.0 units  
- **Cooldown:** 0.8 seconds  
- **Projectile Speed:** 2.0 units/sec
- **Projectile Life:** range / speed
- **Metal Scrap Cost:** 1000
- **Role & Traits:** Close-range powerhouse; ideal for taking down tough enemies quickly. 
- **Lore:** Forged from the bones and scales of ancient beasts, Dino Towers launch fireballs that scorch everything in their path. Their ferocious roars echo across the battlefield, intimidating foes before they even reach your defenses.

---

### **Cavemen Tower**  
<img width="300" height="300" alt="bone_tower" src="https://github.com/UQcsse3200/2025-studio-4/blob/9e622e891b7fdfbbbf61f84f1d309dd24ae356db/source/core/assets/images/cavemen.png" />

The Cavemen Tower is a long-range sniper manned by resourceful hunters. Though its damage is modest, it picks off enemies from a distance using firearms scavenged from fallen AI bots. It excels at softening enemies before they reach the front lines.

- **Damage:** 3  
- **Range:** 5.0 units  
- **Cooldown:** 0.8 seconds  
- **Projectile Speed:** 2.0 units/sec
- **Projectile Life:** range / speed
- **Metal Scrap Cost:** 750
- **Role & Traits:** Sniper/support; excellent for controlling wide areas and picking off enemies early.
- **Lore:** Cavemen Towers are staffed by expert marksmen armed with guns salvaged from defeated AI bots. With sharp eyes and steady hands, they make sure nothing slips through their sights.

---

### **Pterodactyl Tower**
<img width="300" height="300" alt="pteradactyl" src="https://github.com/user-attachments/assets/c6c9959c-220f-4509-9fda-7999e5092b57" />

The Pterodactyl Tower is a swift aerial defender that circles its nest in constant motion. From above, it bombards enemies in all directions with a barrage of bone spikes. While its individual shots deal moderate damage, its wide attack radius and relentless coverage make it a powerful guardian against swarming foes.

- **Damage:** 5
- **Range:** 3.0 units
- **Cooldown:** 1.0 seconds
- **Projectile Speed:** 15.0 units/sec
- **Projectile Life:** range / speed
- **Titanium Core Cost:** 50
- **Role & Traits:** Area defense; excels at hitting multiple targets within close proximity, providing consistent 360° coverage. Ideal for protecting key structures or chokepoints from fast-moving or numerous enemies.
- **Lore:** Hatched from a relic nest of ancient beasts, the Pterodactyl Tower binds its fierce instincts to modern defense systems. Its wings never tire, and its piercing shrieks echo across the battlefield as it defends its territory with primal fury.

---

### **Super Caveman Tower**
<img width="300" height="300" alt="idle_1-3" src="https://github.com/user-attachments/assets/5e38df31-042b-4845-9ce2-cadddc7fed43" />

The Super Cavemen Tower is a hyper-powered hunter whose eyes blaze with deadly laser energy. It unleashes devastating beams that cut through enemies with unparalleled force, turning even the toughest foes into ash. Its sheer power makes it a fearsome presence on the battlefield, capable of breaking enemy lines single-handedly.

- **Damage:** 15
- **Range:** 5.0 units
- **Cooldown:** 1.5 seconds
- **Projectile Speed:** Instant
- **Projectile Life:** N/A (beam hits instantly)
- **Metal Scrap Cost:** 2000
- **Role & Traits:** Heavy damage/dealer; excels at eliminating high-priority targets and punishing clustered enemies with precision laser strikes.
- **Lore:** Super Cavemen are the result of experimental enhancements on elite hunters. With eyes that burn with laser fury and muscles honed to perfection, they strike fear into all who dare approach their territory.

---

### **Totem Tower**
<img width="300" height="300" alt="idle_1-2" src="https://github.com/user-attachments/assets/30921a47-b9b9-49c2-ac3a-9127aa114437" />

The Totem Tower is a mystical artifact that radiates ancient energy across the battlefield. Rather than attacking directly, it empowers nearby towers, enhancing their strength and ensuring they perform at their peak. Its presence turns ordinary defenses into formidable threats.

- **Damage:** 0
- **Range:** 4.0 units
- **Cooldown:** 0
- **Projectile Speed:** 5.0 units/sec
- **Projectile Life:** 2 seconds
- **Titanium Core Cost:** 150
- **Role & Traits:** Support/booster; excels at strengthening nearby towers, making it invaluable for amplifying overall defensive capabilities.
- **Lore:** Totem Towers are relics of a forgotten civilization, imbued with ancient magic that resonates with nearby machinery. Their mystical aura inspires and empowers all who stand within its influence.

---

### **Bank Tower**
<img width="300" height="300" alt="idle_1" src="https://github.com/user-attachments/assets/1b6bbb58-b206-4a70-8063-8736656b539a" />

The Bank Tower is a strategic financial hub that generates a steady flow of currency for the player. While it does not engage enemies directly, its reliable income allows for faster tower upgrades and the deployment of powerful defenses.

- **Damage:** 0
- **Range:** 0 units
- **Cooldown:** 10.0 seconds
- **Projectile Speed:** N/A
- **Projectile Life:** N/A
- **Titanium Core Cost:** 200
- **Role & Traits:** Support/economy; excels at providing consistent resources, enabling players to expand and strengthen their defenses more efficiently.
- **Lore:** Bank Towers are fortified vaults staffed by clever financiers. Their mechanisms mint currency from the battlefield itself, ensuring that wealth flows steadily to fund the defense of the realm.

---

### **Raft Tower**

<img width="300" height="300" alt="raft" src="https://github.com/user-attachments/assets/9e6c958c-85e4-4c8b-84d1-f1c5bae50243" />

The Raft Tower is a sturdy Viking vessel that patrols the waters with a skilled archer aboard. From its floating platform, it unleashes a steady volley of arrows at approaching enemies, providing crucial coverage over aquatic terrain where other towers cannot stand.

* **Damage:** 15
* **Range:** 3.0 units
* **Cooldown:** 1.5 seconds
* **Projectile Speed:** 5.0 units/sec
* **Projectile Life:** 2 seconds
* **Titanium Core Cost:** 250
* **Role & Traits:** Water-based attacker; reliable mid-range damage dealer ideal for defending waterways and bridging gaps in land-based defenses.
* **Lore:** Raft Towers are crewed by fearless Viking archers who mastered both sea and bow. Their handmade ships drift silently across the water, striking down enemies before they can ever reach the shore.

---

### **Frozen Mammoth Skull Tower**

<img width="300" height="300" alt="frozenmamoothskull" src="https://github.com/user-attachments/assets/86ba6da5-dd4b-4a93-b164-8c57d016c7fb" />

The Frozen Mammoth Skull Tower harnesses the chilling power of an ancient giant preserved in ice. With each blast, it hurls shards of frozen energy that slow and weaken enemies caught in their path. Its icy aura makes it a formidable tool for controlling large groups and delaying enemy advances.

* **Damage:** 22
* **Range:** 4.0 units
* **Cooldown:** 1.3 seconds
* **Projectile Speed:** 6.0 units/sec
* **Projectile Life:** 2 seconds
* **Titanium Core Cost:** 300
* **Role & Traits:** Crowd control/support; inflicts cold damage and slows enemies, making it ideal for managing heavy waves and buying time for stronger towers to strike.
* **Lore:** The Frozen Mammoth Skull Tower channels the lingering spirit of a long-extinct titan. Its frosty breath echoes through the ages, freezing all who dare tread near its glacial domain.

---

### **Boulder Catapult Tower**

<img width="300" height="300" alt="bouldercatapult" src="https://github.com/user-attachments/assets/6bc3173e-aa58-4c29-ae24-0e08469d19c3" />

The Boulder Catapult Tower is a massive siege engine designed to crush anything in its path. With each launch, it hurls enormous boulders that shatter on impact, damaging and staggering multiple enemies in a single strike. Though its rate of fire is slow, each shot delivers devastating area damage that can turn the tide of battle.

* **Damage:** 40
* **Range:** 7.0 units
* **Cooldown:** 2.0 seconds
* **Projectile Speed:** 8.0 units/sec
* **Projectile Life:** 2 seconds
* **Titanium Core Cost:** 500
* **Role & Traits:** Area damage/heavy artillery; excels at breaking clustered enemy formations and providing long-range bombardment. Best used to complement faster-firing support towers.
* **Lore:** Constructed under the guidance of ancient village shamans, the Boulder Catapult Tower channels raw strength and earth’s fury. Each stone it launches carries the weight of the mountains themselves, crushing all who stand in its way.

---

### **Village Shaman Tower**

<img width="400" height="400" alt="idle_1" src="https://github.com/user-attachments/assets/8494756a-deb3-4d93-82dc-624f5cf2a99e" />
<img width="400" height="400" alt="idle_2" src="https://github.com/user-attachments/assets/c6655263-d9e2-41b0-8fa3-4a97f40d7bcc" />



The Village Shaman Tower is a conduit of ancient mystical energy, wielding the raw power of nature itself. It fires bursts of magic that arc between enemies, chaining lightning across the battlefield to strike multiple foes at once. Its attacks are unpredictable yet devastating, making it a valuable asset against clustered waves.

* **Damage:** 18
* **Range:** 3.5 units
* **Cooldown:** 1.0 second
* **Projectile Speed:** 5.0 units/sec
* **Projectile Life:** 2 seconds
* **Neurochip Cost:** 350
* **Role & Traits:** Magic/chain damage; excels at hitting multiple targets with a single cast, making it ideal for handling groups of lightly armored enemies.
* **Lore:** The Village Shaman Tower draws its strength from ancient spirits and forgotten rituals. Guided by wisdom older than time, its chants summon lightning and energy from the skies, striking down enemies with divine precision.

---
# UML Diagram
<img width="500" height="500" alt="idle_1" src="https://github.com/user-attachments/assets/ceb68da7-7ad5-4f7f-9270-3e3261f5162d" />

***