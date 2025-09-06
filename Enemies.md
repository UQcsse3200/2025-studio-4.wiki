## Enemy Types
## Grunt Enemy
The grunt is the most common enemy unit in the cyberpunk wastelands. Medium weight and balanced, they lack any spectacular traits, but their sheer numbers make them a constant threat. Do not underestimate them—when ignored, they can swarm defenses and drain your resources.
* 	Health: Moderate
* 	Damage: Low
* 	Speed: Medium
*       Currency:
*       Points:
*       Weakness:
*       Resistance:
* 	Special Traits: None
* 	Tactical Role: Fodder unit, designed to soak up early firepower and overwhelm with numbers.

Lore: Grunts are mass-produced cyber-soldiers, outfitted with low-cost exosuits and energy rifles. They are often deployed in waves by crime syndicates or rogue AIs to test your defenses.

<img width="200" height="200" alt="base_enemy" src="https://github.com/user-attachments/assets/ed2d61ff-1607-49b8-9da8-b5b444f88266" />

## Tank Enemy
The tank is a slow-moving heavyweight unit, armored to withstand enormous amounts of punishment. While sluggish, its heavy cannon can devastate defenses if it gets into range. Defeating a tank often requires concentrated firepower or high-damage towers.
* 	Health: Very High
* 	Damage: High
* 	Speed: Very Slow
*       Currency:
*       Points:
*       Weakness:
*       Resistance:
* 	Special Traits: Resistant to small-arms fire, weak to armor-piercing or explosive weapons.
* 	Tactical Role: Siege unit, designed to break strongholds and soak tower fire.

Lore: Built from salvaged military hardware, tanks are often repurposed by warlords or hacked AI systems. Their glowing energy cores hint at unstable but devastating power supplies.

<img width="200" height="200" alt="tank_enemy" src="https://github.com/user-attachments/assets/ba33ac11-7411-4e5f-9862-da57df7b6d88" />

## Drone Enemy
The drone is a lightweight, fast-moving aerial enemy. Agile and difficult to hit, drones dart across the battlefield, bypassing ground-based obstacles and exploiting weak anti-air defenses. While fragile, their speed makes them a dangerous distraction.
* 	Health: Low
* 	Damage: Low to Medium
* 	Speed: Very Fast
*       Currency:
*       Points:
*       Weakness:
*       Resistance:
* 	Special Traits: Flying unit, ignores ground traps and walls.
* 	Tactical Role: Harassment unit, designed to force the player to build anti-air towers and split defenses.

Lore: Drones are automated hunter-killers, originally designed for surveillance in neon-lit megacities. Their repurposed plasma cutters make them lethal in swarms, overwhelming unprepared defenses.

<img width="200" height="200" alt="drone_enemy" src="https://github.com/user-attachments/assets/34c465ba-52ae-4e49-80a4-c5e205c34c66" />

## Boss Enemy
The boss bot is a huge mechanical beast, capable of inflicting severe damage in short bursts. Its armour provides a significant health boost, and upon defeat the bot splits into three smaller grunt ememies (to be implemented...). Be sure to target this enemy early, defeating it near the base might let grunts through!
* 	Health: Very High
* 	Damage: Very High
* 	Speed: Very Slow
*       Currency:
*       Points:
*       Weakness:
*       Resistance:
* 	Special Traits: Weak to armour-piercing or explosive weapons. Splits into three grunt enemies when defeated.
* 	Tactical Role: Designed to be a primary target that allows faster, weaker enemies to pass.

Lore: Designed by the US Department of Defence, the boss bot once fought alongside humans against the robot horde. But one decisive battle proved disastrous, with an AI virus infecting the robot's neural core. This beast is now corrupted and seeks only to annihilate humanity.

<img width="200" height="300" alt="boss_enemy" src="https://github.com/user-attachments/assets/8c280629-1760-4519-a827-3732d9a7f63b" />

## Divider Enemy
The Divider enemy is a formidable foe, with its tankier than usual health and slightly lower damage and speed it might seem like an easy target, but don't be fooled. Once killed, the Divider releases its children Dividers who are faster in speed and pack more damage. One mistake and this one will surely pass all your defences.
* 	Health: Very High, then Very Low
* 	Damage: Very Low, then Very High
* 	Speed: Very Slow, then Very Fast
*       Currency:
*       Points:
*       Weakness:
*       Resistance:
* 	Special Traits: Spawns little children Dividers upon death.
* 	Tactical Role: Designed to be able to catch people off guard who focus too much on weaker enemies.

Lore: The works of a mad scientist gone crazy by AI, the concept of the Divider was initially made to be used in medicine as a way to target patient's illnesses at a microscopic level. At least that was until the military took over the project...

<img width="220" height="200" alt="output-onlinepngtools" src="https://github.com/user-attachments/assets/0eb5521b-7836-4c85-8fdb-8d5af0d3be03" />

***

# Advanced Enemy Strategies

Enemies rarely attack alone. Expect mixed-unit waves combining these types:
* 	Grunt + Tank combo: Grunts shield the tank by overwhelming defenses while the tank delivers crushing blows.
* 	Drone swarms: Fast-moving air units that distract towers, letting ground forces advance unopposed.
* 	Staggered assault: Waves arrive in timed intervals, forcing players to spread resources thin.

***
# UML Graph for Enemy Factories

<img width="1950" height="550" alt="UML" src="https://github.com/user-attachments/assets/62b776a0-cb43-41e7-ade3-97ed5431800b" />

***

# Test Plan
## Sprint 1
1. Ensure that textures for each enemy type are being imported and applied correctly, this will be done visually while the game is running.
2. Ensure that enemy types are dealing correct damage, moving at correct speeds, and have correct healths, this will be done with unit tests.
3. Ensure that enemies do not collide with each other, this will be done visually while the game is running.
4. Ensure that enemies follow their target, this will be done visually while the game is running.
5. Ensure enemies die correctly, this will be done with both visual and unit tests.
6. Ensure enemy stats update when changing difficulty, this will be done with unit tests.
7. Ensure that enemy damage scales appropriately with resistances and weaknesses, this will be done with unit tests.
8. Ensure that a win/lose condition is enforced, this will be done with unit tests.

## Sprint 2
1. Ensure that enemies drop the correct amount of currency when killed, this will be done with unit tests.
2. Ensure that enemies follow paths without deviation, this will be done visually while the game is running.
3. Ensure that enemies are spawned in consecutive waves instead of all at once, this will be done visually while the game is running.
4. Ensure that enemies interact with the damage type of towers and take damage scaled with their weaknesses or resistances, this will be done with unit tests.
5. Ensure that enemies give correct amount of points to the player when killed contributing to their overall score, this will be done with unit tests.
6. Ensure that enemies do not collide with each other on the path such that they are pushed off it, this will be done visually while the game is running.
7. Ensure that enemies are not spawned inside each other such that they are spread out during the wave, this will be done visually while the game is running.