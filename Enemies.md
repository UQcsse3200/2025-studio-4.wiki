# Overview
The Enemies system manages spawning, enemy types, textures, damage, pathing logic, and wave mechanics, with enemy waves threatening the player base and being countered by heroes and towers. Enemies follow map checkpoints via a chase task to simulate path ‑following, and on death they drop in game currency and score points. All enemy textures and animations were created using generative AI models with free copyright access.

# Key Components

## `CombatStatsComponent`
A component that defines the combat related stats of an enemy, such as health, damage, resistance, and weakness. All of these can be changed using the provided getters and setters.
- Field `health`: The total health of the enemy.
- Field `damage`: The damage dealt by the enemy.
- Field `resistance`: The damage type the enemy is resistant to.
- Field `weakness`: The damage type the enemy is weak against.

## `WaypointComponent`
A component that manages the movement of an enemy along a series of waypoints. It tracks the current waypoint and updates the enemy's target as it progresses.
- Field `waypoints`: A list of waypoints the enemy follows.
- Field `currentWaypointIndex`: The index of the current waypoint.
- Field `speed`: The movement speed of the enemy.

- Method `setCurrentWaypointIndex`: Updates the current waypoint index.
- Method `getNextWaypoint`: Retrieves the next waypoint in the list.
- Method `hasMoreWaypoints`: Returns true if there are more waypoints to follow.

## `Clickable`
A component that makes the enemy interactable by the player. It defines the clickable area around the enemy.  
- Field `clickRadius`: The radius within which the enemy can be clicked.

## `AntiProjectileComponent`
This component serves as a counter to tower projectiles and can only be shot by tank enemies. They are tagged with an `InterceptorTagComponent` to differentiate themselves from tower projectiles (and avoid interception by other antiprojectiles). When a tower projectile is intercepted, both the projectile and antiprojectile are destroyed and disposed of.
- Field `range`: The radius within which tower projectiles can be detected and shot at.
- Field `cooldown`: The time a tank enemy must wait before it can shoot another antiprojectile.
- Field `speed`: The speed at which the antiprojectile can travel across the map.
- Field `lifetime`: The maximum amount of time the antiprojectile can exist before being automatically disposed.

## `DroneEnemyFactory`
An example of one of the enemy factory classes. It is used for easy and consistent enemy creation.
- Method `createDroneEnemy`: Creates a drone enemy with the specified waypoints, player reference, and difficulty level.
- Method `updateChaseTarget`: Updates the target entity the drone is chasing.
- Method `updateSpeed`: Updates the movement speed of the drone.
- Method `destroyEnemy`: Handles the destruction of the drone, including dropping currency and awarding points.

## `DifficultyScaling`
The `Difficulty` enum is used to scale enemy stats (e.g., health and damage) based on the selected difficulty level (`EASY`, `MEDIUM`, `HARD`).

## Example Initialization of Drone in `ForestGameArea`
&lt;img width=&quot;1056&quot; height=&quot;177&quot; alt=&quot;dronespawn&quot; src=&quot;https://github.com/user-attachments/assets/fa4742cc-197b-4dbf-8069-1e82676b427f&quot; /&gt;

## Enemy Types
Enemies come in a variety of different speeds, damage values, and health levels. Some enemies have special abilities, weaknesses and/or resistances.

### Grunt Enemy
The grunt is the most common enemy unit in the cyberpunk wastelands. Medium weight and balanced, it speeds up as it is attacked. Their sheer numbers make them a constant threat. Do not underestimate them—when ignored, they can swarm defenses and drain your resources.
* Health: Moderate
* Damage: Low
* Speed: Medium
* Special Traits: Movement speed increases as their health decreases.
* Tactical Role: Fodder unit, designed to soak up early firepower and overwhelm with numbers.

Lore: Grunts are mass‑produced cyber‑soldiers outfitted with low‑cost exosuits and energy rifles. They are often deployed in waves by crime syndicates or rogue AIs to test your defenses.
* Currency: Low
* Points: Low
* Weakness: None
* Resistance: None

&lt;img width=&quot;200&quot; height=&quot;200&quot; alt=&quot;base_enemy&quot; src=&quot;https://github.com/user-attachments/assets/ed2d61ff-1607-49b8-9da8-b5b444f88266&quot; /&gt;

### Tank Enemy
The tank is a slow‑moving heavyweight unit, armoured to withstand enormous amounts of punishment. While sluggish, its heavy cannon can devastate defenses with antiprojectiles if in range. Defeating a tank often requires concentrated firepower or high‑damage towers.
* Health: Very High
* Damage: High
* Speed: Very Slow
* Special Traits: Can intercept tower projectiles with antiprojectiles.
* Tactical Role: Siege unit, designed to break strongholds, soak tower fire and cover other enemies by intercepting projectiles.

Lore: Built from salvaged military hardware, tanks are often repurposed by warlords or hacked AI systems. Their glowing energy cores hint at unstable but devastating power supplies.
* Currency: High
* Points: High
* Weakness: None
* Resistance: None

#### Special Attack: The tank enemy features the unique ability to shoot tower projectiles mid‑air, protecting itself from some amount of incoming damage!

&lt;img width=&quot;200&quot; height=&quot;200&quot; alt=&quot;tank_enemy&quot; src=&quot;https://github.com/user-attachments/assets/ba33ac11-7411-4e5f-9862-da57df7b6d88&quot; /&gt;

### Drone Enemy
The drone is a lightweight, fast‑moving aerial enemy. Agile and difficult to hit, drones dart across the battlefield, bypassing ground‑based obstacles and exploiting weak anti‑air defenses. While fragile, their speed makes them a dangerous distraction.
* Health: Low
* Damage: Low to Medium
* Speed: Very Fast
* Special Traits: Flying unit, ignores ground traps and walls.
* Tactical Role: Harassment unit, designed to force the player to build anti‑air towers and split defenses.

Lore: Drones are automated hunter‑killers, originally designed for surveillance in neon‑lit megacities. Their repurposed plasma cutters make them lethal in swarms, overwhelming unprepared defenses.
* Currency: Low
* Points: Low
* Weakness: Vulnerable to concentrated anti‑air fire or splash damage.
* Resistance: Ground‑based traps and walls have no effect.

&lt;img width=&quot;200&quot; height=&quot;200&quot; alt=&quot;drone_enemy&quot; src=&quot;https://github.com/user-attachments/assets/34c465ba-52ae-4e49-80a4-c5e205c34c66&quot; /&gt;

### Boss Enemy
The boss bot is a huge mechanical beast, capable of inflicting severe damage in short bursts. Its armour provides a significant health boost, so be sure to target this enemy early!
* Health: Very High
* Damage: Very High
* Speed: Very Slow
* Special Traits: Huge health bar makes this one tough to defeat.
* Tactical Role: Designed to be a primary target that allows faster, weaker enemies to pass.

Lore: Designed by the US Department of Defence, the boss bot once fought alongside humans against the robot horde. With an AI virus infecting the robot's neural core, this beast is now corrupted and seeks only to annihilate humanity.
* Currency: Very High
* Points: Very High
* Weakness: None
* Resistance: None

&lt;img width=&quot;200&quot; height=&quot;300&quot; alt=&quot;boss_enemy&quot; src=&quot;https://github.com/user-attachments/assets/8c280629-1760-4519-a827-3732d9a7f63b&quot; /&gt;

### Divider Enemy
The Divider enemy is a formidable foe. With tankier‑than‑usual health and slightly lower damage and speed it might seem like an easy target, but don't be fooled. Once killed, the Divider releases its children Dividers, who are faster and pack more damage. One mistake and this one will surely pass all your defenses.
* Health: Very High, then Very Low
* Damage: Very Low, then Very High
* Speed: Very Slow, then Very Fast
* Special Traits: Spawns little children Dividers upon death.
* Tactical Role: Designed to catch people off guard who focus too much on weaker enemies.

Lore: The work of a mad scientist driven insane by AI, the concept of the Divider was initially made to be used in medicine as a way to target patients' illnesses at a microscopic level. At least that was until the military took over the project...
* Currency: Moderate, then Very Low
* Points: Moderate, then Very Low
* Weakness: Area‑of‑effect or explosive damage can destroy both the parent and spawned children quickly.
* Resistance: High resistance to single‑target damage until it splits.

&lt;img width=&quot;220&quot; height=&quot;200&quot; alt=&quot;output-onlinepngtools&quot; src=&quot;https://github.com/user-attachments/assets/0eb5521b-7836-4c85-8fdb-8d5af0d3be03&quot; /&gt;
&lt;img width=&quot;85&quot; height=&quot;80&quot; alt=&quot;output-onlinepngtools&quot; src=&quot;https://github.com/user-attachments/assets/0eb5521b-7836-4c85-8fdb-8d5af0d3be03&quot; /&gt;
&lt;img width=&quot;85&quot; height=&quot;80&quot; alt=&quot;output-onlinepngtools&quot; src=&quot;https://github.com/user-attachments/assets/0eb5521b-7836-4c85-8fdb-8d5af0d3be03&quot; /&gt;
&lt;img width=&quot;85&quot; height=&quot;80&quot; alt=&quot;output-onlinepngtools&quot; src=&quot;https://github.com/user-attachments/assets/0eb5521b-7836-4c85-8fdb-8d5af0d3be03&quot; /&gt;

### Speeder Enemy

The Speeder is a boss‑tier assault unit that begins sluggish but builds unstoppable momentum over time. Its acceleration is gradual, but once it gains speed, few defenses can react fast enough to stop it. Early in its approach, it’s vulnerable — but if ignored, it becomes a deadly force capable of overwhelming even fortified bases.
* Health: Very High
* Damage: Very High
* Speed: Starts Very Slow → Accelerates to Very Fast
* Special Traits: Gradual acceleration; becomes harder to target or slow down once at top speed.
* Tactical Role: Endurance boss — tests players’ ability to neutralize threats before they gain momentum. Prioritize burst or slowing effects early to prevent a devastating charge.

Lore: Engineered from experimental hover technology, Speeders are remnants of high‑speed transport drones corrupted by rogue AI warlords. Their propulsion cores hum with unstable plasma, growing hotter and faster as they move. Many defenders have learned the hard way — what starts as a lumbering hulk can end as a blinding missile of destruction.
* Currency: Very High
* Points: Very High
* Weakness: Early‑phase attacks, slowing or freezing effects, high burst damage before acceleration.
* Resistance: Sustained damage over time and weak crowd control once fully accelerated.

&lt;img width=&quot;200&quot; height=&quot;200&quot; alt=&quot;die1&quot; src=&quot;https://github.com/user-attachments/assets/50ce6e62-42e8-4a31-b972-17c7db7c271f&quot; /&gt;

***

## Advanced Enemy Strategies

Enemies rarely attack alone. Expect mixed‑unit waves combining these types:
* Grunt + Tank combo: Grunts shield the tank by overwhelming defenses while the tank delivers crushing blows.
* Drone swarms: Fast‑moving air units that distract towers, letting ground forces advance unopposed.
* Staggered assault: Waves arrive in timed intervals, forcing players to spread resources thin.

## Systems and Behaviours
**Pathing:** Enemies use a built‑in `ChaseTask` to traverse a series of map checkpoints, providing path‑following behaviour along designed lanes.

**Death and drops:** On death, enemies award in‑game currency and score points that feed progression and ranking systems.

**Assets:** Enemy textures and animations are provided by generative AI sources with free‑copyright usage.

**Tinting:** Enemies will slowly turn to more intense shades of red as they lose health, indicating to the player how much health the enemies still have remaining.

**Advanced Mechanics:** To increase the variability and difficulty of the game, as some enemy types lose health their speed stats are changed to make them speed up. Additionally, some maps will have variable path types which will impact enemies differently; causing them to slow down or speed up depending on the interaction of the enemy type and the ground type.

***
## UML Graphs
### Enemy Factories (Sprint 2 Update)
Enemy factories are responsible for instantiating the different enemy archetypes, their textures, and linking behaviours, aligning with the engine’s configuration. Refer to the UML graph and factory definitions to add or modify enemy types consistently with project conventions.

&lt;img width=&quot;1943&quot; height=&quot;609&quot; alt=&quot;UML&quot; src=&quot;https://github.com/user-attachments/assets/31c0acb7-6edf-4f25-89d2-ad7fe9626859&quot; /&gt;

***
## Implementation
### Spawn Enemies
All enemy types have a simple `spawn` method that allows them to be added to the map; see the example for the grunt enemy:

&lt;img width=&quot;657&quot; height=&quot;133&quot; alt=&quot;Screenshot 2025-09-18 at 09 27 42&quot; src=&quot;https://github.com/user-attachments/assets/fdf00ccb-d8be-4463-9aae-de4a1588dd7f&quot; /&gt;

Developers can call this method when developing new maps, ensuring they specify the number of each type of enemy they would like to spawn:

&lt;img width=&quot;143&quot; height=&quot;199&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/2650bc15-e0c9-4374-b559-7fd672f8b04b&quot; /&gt;

To create waves, developers need to set a rule similar to how the win condition is set that will trigger the next wave of enemies once the current wave has been defeated. Varying rest periods can be implemented as the map designer desires. For parallel waves, the logic needs to be repeated and a separate spawn point specified with its relative coordinates.

### Modify Enemies
All enemy types are developed from a base enemy class; for any class‑wide changes to how enemies work, this is where they should be made:

&lt;img width=&quot;914&quot; height=&quot;533&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/1da2d94c-4edc-4fe0-9664-ff68b3c3d475&quot; /&gt;

To create a new enemy type, simply create a new factory for them, extending the base enemy class type:

&lt;img width=&quot;847&quot; height=&quot;731&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/31da9f2b-9fd5-4fae-ad7e-673cc41c02cf&quot; /&gt;

In extension, any enemy‑specific changes should be made in their respective factories.

### Other Enemy Related Functionality
All configurable properties of enemies can be made within their config files:

&lt;img width=&quot;501&quot; height=&quot;209&quot; alt=&quot;image&quot; src=&quot;https://github.com/user-attachments/assets/82353bf5-019b-41a6-a087-9548e5033e0a&quot; /&gt;

Additional functionality is explained later in this wiki; any changes to them would require modifications to other features to ensure the game still operates properly as they are closely connected methods.
***

## Enemy Functionalities

### Death
When enemies die, they drop both in‑game currency as well as points towards a player's score.  
The amount/type of points and currency that they drop scales depending on the enemy type and the difficulty selected for the round.

For example, on "Medium" difficulty a grunt enemy may drop 2 points and 5 scrap metal and a tank enemy may drop 3 points and 8 scrap metal. If the difficulty were changed to "Hard", then the grunt enemies may now drop 4 points but only 3 scrap and the tank enemy 5 points and 4 scrap. These amounts are for example and not reflective of in‑game amounts.

### Animations, Sounds and Textures
Each enemy texture was created by generative AI models with free copyright access; sprite sheets were then created manually using the textures and animated. The explosions were made by marcovector and the dust clouds by Freepik. Both were sourced from Freepik.

Enemies feature unique sound effects that are appropriate to the current game state they are in (e.g., walking, attacking, dying). These are triggered under precise conditions with certain weights determining their probability.

**Enemy Spritesheets:**  

&lt;img width=&quot;1000&quot; height=&quot;500&quot; alt=&quot;Grunt Spritesheet&quot; src=&quot;https://github.com/user-attachments/assets/763d43cd-557a-458c-9c38-38e818175292&quot; /&gt;
&lt;img width=&quot;1000&quot; height=&quot;185&quot; alt=&quot;Divider Spritesheet&quot; src=&quot;https://github.com/user-attachments/assets/6a30931c-4c09-424e-b07a-8fb034f3fce5&quot; /&gt;
&lt;img width=&quot;2048&quot; height=&quot;384&quot; alt=&quot;tank_enemy_spritesheet&quot; src=&quot;https://github.com/user-attachments/assets/700f7043-dc26-44eb-bf2b-d8a4d20a9e58&quot; /&gt;
&lt;img width=&quot;819&quot; height=&quot;307&quot; alt=&quot;Drone Spritesheet&quot; src=&quot;https://github.com/user-attachments/assets/64f8c740-b58d-4179-8d53-e97005de7a5a&quot; /&gt;
&lt;img width=&quot;1000&quot; height=&quot;280&quot; alt=&quot;Boss Spritesheet-min&quot; src=&quot;https://github.com/user-attachments/assets/8c57e070-261c-4838-bebd-c979eec87a9c&quot; /&gt;
&lt;img width=&quot;1000&quot; height=&quot;600&quot; alt=&quot;Speedster_Spritesheet&quot; src=&quot;https://github.com/user-attachments/assets/2bb2be7a-c896-4485-8a28-d569abd09e9f&quot; /&gt;

### Tank Antiprojectile Spritesheet:

Tanks are capable of intercepting tower projectiles by shooting antiprojectiles. They are designed with a flame‑like appearance, coloured pink to fit the game theme/maps.

&lt;img width=&quot;512&quot; height=&quot;512&quot; alt=&quot;tank_projectile_spritesheet&quot; src=&quot;https://github.com/user-attachments/assets/73dc7440-4b45-498d-980e-9fbd83e197d7&quot; /&gt;

### Sound Effects:

The sound effects were sourced from Pixabay, OpenGameArt and Incompetech. The laser sound effects were made by dklon. Some movement sounds were made by Little Robot Sound Factory found at www.littlerobotsoundfactory.com. The Boss music is "Final Battle of the Dark Wizards" Kevin MacLeod (incompetech.com) licensed under Creative Commons: By Attribution 4.0 License http://creativecommons.org/licenses/by/4.0/.

**Boss:**
[[Boss_lazer.wav](https://github.com/user-attachments/files/23056767/Boss_lazer.wav)](https://github.com/user-attachments/files/23056767/Boss_lazer.wav)
[[Boss_Walk_1.wav](https://github.com/user-attachments/files/23056768/Boss_Walk_1.wav)](https://github.com/user-attachments/files/23056768/Boss_Walk_1.wav)
[[Boss_Walk_2.wav](https://github.com/user-attachments/files/23056771/Boss_Walk_2.wav)](https://github.com/user-attachments/files/23056771/Boss_Walk_2.wav)
[[Boss Music.mp3](https://github.com/user-attachments/files/23056772/Boss.Music.mp3)](https://github.com/user-attachments/files/23056772/Boss.Music.mp3)
[[Boss_Death.wav](https://github.com/user-attachments/files/23056773/Boss_Death.wav)](https://github.com/user-attachments/files/23056773/Boss_Death.wav)

**Divider:**
[[Divider_Death.mp3](https://github.com/user-attachments/files/23056774/Divider_Death.mp3)](https://github.com/user-attachments/files/23056774/Divider_Death.mp3)
[[Divider_Random_Noise.mp3](https://github.com/user-attachments/files/23056775/Divider_Random_Noise.mp3)](https://github.com/user-attachments/files/23056775/Divider_Random_Noise.mp3)
[[Divider_Walk.mp3](https://github.com/user-attachments/files/23056776/Divider_Walk.mp3)](https://github.com/user-attachments/files/23056776/Divider_Walk.mp3)
[[Divider_Attack.mp3](https://github.com/user-attachments/files/23056778/Divider_Attack.mp3)](https://github.com/user-attachments/files/23056778/Divider_Attack.mp3)

**Drone:**
[[Drone_Death.mp3](https://github.com/user-attachments/files/23056780/Drone_Death.mp3)](https://github.com/user-attachments/files/23056780/Drone_Death.mp3)
[[Drone_Random_Noise.mp3](https://github.com/user-attachments/files/23056781/Drone_Random_Noise.mp3)](https://github.com/user-attachments/files/23056781/Drone_Random_Noise.mp3)
[[Drone_Walk.mp3](https://github.com/user-attachments/files/23056782/Drone_Walk.mp3)](https://github.com/user-attachments/files/23056782/Drone_Walk.mp3)
[[Drone_Attack.wav](https://github.com/user-attachments/files/23056783/Drone_Attack.wav)](https://github.com/user-attachments/files/23056783/Drone_Attack.wav)

**Grunt:**
[[Grunt_Death.mp3](https://github.com/user-attachments/files/23056787/Grunt_Death.mp3)](https://github.com/user-attachments/files/23056787/Grunt_Death.mp3)
[[Grunt_Random_Noise.mp3](https://github.com/user-attachments/files/23056784/Grunt_Random_Noise.mp3)](https://github.com/user-attachments/files/23056784/Grunt_Random_Noise.mp3)
[[Grunt_Walk.mp3](https://github.com/user-attachments/files/23056785/Grunt_Walk.mp3)](https://github.com/user-attachments/files/23056785/Grunt_Walk.mp3)
[[Grunt_Attack.wav](https://github.com/user-attachments/files/23056786/Grunt_Attack.wav)](https://github.com/user-attachments/files/23056786/Grunt_Attack.wav)

**Speedster:**
[[Speedster_Death.mp3](https://github.com/user-attachments/files/23056790/Speedster_Death.mp3)](https://github.com/user-attachments/files/23056790/Speedster_Death.mp3)
[[Speedster_Random_Noise.mp3](https://github.com/user-attachments/files/23056791/Speedster_Random_NOise.mp3)](https://github.com/user-attachments/files/23056791/Speedster_Random_NOise.mp3)
[[Speedster_Walk.mp3](https://github.com/user-attachments/files/23056792/Speedster_Walk.mp3)](https://github.com/user-attachments/files/23056792/Speedster_Walk.mp3)
[[Speedster_Attack.mp3](https://github.com/user-attachments/files/23056793/Speedster_Attack.mp3)](https://github.com/user-attachments/files/23056793/Speedster_Attack.mp3)

**Tank:**
[[Tank_Death.mp3](https://github.com/user-attachments/files/23056804/Tank_Death.mp3)](https://github.com/user-attachments/files/23056804/Tank_Death.mp3)
[[Tank_Random_Noise.mp3](https://github.com/user-attachments/files/23056805/Tank_Random_Noise.mp3)](https://github.com/user-attachments/files/23056805/Tank_Random_Noise.mp3)
[[Tank_Walk.mp3](https://github.com/user-attachments/files/23056806/Tank_Walk.mp3)](https://github.com/user-attachments/files/23056806/Tank_Walk.mp3)
[[Tank_Attack.mp3](https://github.com/user-attachments/files/23056807/Tank_Attack.mp3)](https://github.com/user-attachments/files/23056807/Tank_Attack.mp3)

### ChaseTask
Enemies use the built‑in chase task logic to target a series of checkpoints on a map to give the illusion of the enemies following a path. These checkpoints are iterated through as the enemy reaches each one until the enemy reaches the player's base (or is killed). At this point the enemy deals a single damage amount to the player's health and is despawned. This technique relies on paths being created with 90‑degree angle bends (no curves); in theory it could work with curves but would require many more checkpoints to make the illusion convincing.

***

## Test Plan
See the Enemies Test Plan for scenarios covering loading, animations, AI pathing, death/drops, and integration with currency and scoring systems. Testing should validate wave compositions, special split/spawn behaviours, and air/ground interactions to prevent regressions in tower targeting and balance.  
https://github.com/UQcsse3200/2025-studio-4/wiki/Enemies-Test-Plan