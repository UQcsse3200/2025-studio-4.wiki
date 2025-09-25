# Introduction
Enemies are a critical element of the tower defence game, without them the game has no challenge element. Enemies must be balanced in a way that they are challenging yet fair. Therefore, proper testing and validation is critical for the playability of the game. Henceforth, this test plan outlines how this was enforced.

Validation is located at the bottom of the page.

# Test Plan for Enemy Features
## Objective
To validate the behaviour of all enemy types, by ensuring that the rules of the game are enforced and enemies appear appropriately.

## Method
## Sprint 1
### Test Case 1: EnemyTextureImport
Objective: To validate that textures for each enemy type are being imported and applied correctly.

Steps:
1. Launch the game in a development environment.
2. Spawn instances of each enemy type in the game world.
3. Observe the rendered enemies during gameplay.
4. Verify visually that the correct textures are displayed without distortions or missing elements.

### Test Case 2: EnemyStatsValidation
Objective: To validate that enemy types deal correct damage, move at correct speeds, and have correct health values.

Steps:
1. Create a unit test class for enemy entities.
2. Instantiate enemy objects with default configurations.
3. Simulate damage dealing, movement, and health checks.
4. Assert that damage output, speed, and health match expected values.

### Test Case 3: EnemyCollisionAvoidance
Objective: To validate that enemies do not collide with each other.

Steps:
1. Launch the game in a development environment.
2. Spawn multiple enemies in close proximity.
3. Allow enemies to move and interact during gameplay.
4. Observe visually that no overlapping or collision occurs between enemies.

### Test Case 4: EnemyTargetFollowing
Objective: To validate that enemies follow their target correctly.

Steps:
1. Launch the game in a development environment.
2. Spawn enemies and a target entity (e.g., player or tower).
3. Initiate enemy movement towards the target.
4. Observe visually that enemies pursue the target without deviation.

### Test Case 5: EnemyDeathHandling
Objective: To validate that enemies die correctly.

Steps:
1. Create a unit test class for enemy death logic.
2. Instantiate an enemy and reduce its health to zero.
3. Assert that death state is triggered and resources are handled properly.
4. Additionally, launch the game, spawn enemies, reduce health to zero, and observe visually that death animations and removals occur as expected.

### Test Case 6: DifficultyStatsUpdate
Objective: To validate that enemy stats update when changing difficulty.

Steps:
1. Create a unit test class for difficulty adjustments.
2. Instantiate enemies at base difficulty.
3. Change the game difficulty level.
4. Assert that enemy stats (e.g., health, damage) scale to the new difficulty values.

### Test Case 7: DamageScalingWithResistances
Objective: To validate that enemy damage scales appropriately with resistances and weaknesses.

Steps:
1. Create a unit test class for damage calculations.
2. Instantiate an enemy with defined resistances and weaknesses.
3. Apply damage types that match resistances or weaknesses.
4. Assert that the resulting damage taken matches the scaled expectations.

### Test Case 8: WinLoseConditionEnforcement
Objective: To validate that a win/lose condition is enforced.

Steps:
1. Create a unit test class for game conditions.
2. Simulate game states leading to win or lose scenarios (e.g., all enemies defeated or base destroyed).
3. Trigger the condition checks.
4. Assert that the game transitions to win or lose states correctly.

## Sprint 2
### Test Case 1: EnemyCurrencyDrop
Objective: To validate that enemies drop the correct amount of currency when killed.

Steps:
1. Create a unit test class for enemy drops.
2. Instantiate an enemy and simulate its death.
3. Collect the dropped currency.
4. Assert that the amount matches the expected value based on enemy type.

### Test Case 2: PathFollowingWithoutDeviation
Objective: To validate that enemies follow paths without deviation.

Steps:
1. Launch the game in a development environment.
2. Set up a defined path in the game world.
3. Spawn enemies on the path.
4. Observe visually that enemies adhere to the path without straying.

### Test Case 3: WaveBasedSpawning
Objective: To validate that enemies are spawned in consecutive waves instead of all at once.

Steps:
1. Launch the game in a development environment.
2. Initiate a game level with wave spawning.
3. Monitor the spawning sequence over time.
4. Observe visually that enemies appear in waves with intervals between them.

### Test Case 4: TowerDamageInteraction
Objective: To validate that enemies interact with the damage type of towers and take damage scaled with their weaknesses or resistances.

Steps:
1. Create a unit test class for tower-enemy interactions.
2. Instantiate an enemy and a tower with a specific damage type.
3. Simulate the tower attacking the enemy.
4. Assert that damage is scaled correctly based on enemy weaknesses or resistances.

### Test Case 5: EnemyPointContribution
Objective: To validate that enemies give the correct amount of points to the player when killed, contributing to their overall score.

Steps:
1. Create a unit test class for scoring.
2. Instantiate an enemy and simulate its death by the player.
3. Update the player's score.
4. Assert that the points added match the expected value and update the total score.

### Test Case 6: PathCollisionAvoidance
Objective: To validate that enemies do not collide with each other on the path such that they are pushed off it.

Steps:
1. Launch the game in a development environment.
2. Spawn multiple enemies on a shared path.
3. Allow enemies to move along the path.
4. Observe visually that no collisions occur and enemies remain on the path.

### Test Case 7: SpreadOutSpawning
Objective: To validate that enemies are not spawned inside each other such that they are spread out during the wave.

Steps:

1. Launch the game in a development environment.
2. Initiate a wave spawn event.
3. Monitor the positions of spawned enemies.
4. Observe visually that enemies are positioned with spacing and no overlaps.

### Test Case 8: CorrectDifficultyStats
Objective: To validate that enemies have the right health and damage stats after changing their difficulty, and no other stats are changed.

Steps:

1. Create a unit test class for enemy difficulty.
2. Instantiate an enemy with a specified difficulty.
3. Assert that the health, attack, resistances, weaknesses, and speed stats are correct.

## Sprint 3
### Test Case 1:
Objective:

Steps:
1. 
2. 
3. 
4. 

### Test Case 2:
Objective:

Steps:
1. 
2. 
3. 
4. 

### Test Case 3:
Objective:

Steps:
1. 
2. 
3. 
4. 

### Test Case 4:
Objective:

Steps:
1. 
2. 
3. 
4. 

### Test Case 5:
Objective:

Steps:
1. 
2. 
3. 
4. 

## Validation
See the gif below to observe the enemies following the path on the map and the currency increasing with each enemy killed (note: the file size requirements of github lead to this gif being extremely comrpessed):  

![Screen Recording 2025-09-17 at 10 06 49](https://github.com/user-attachments/assets/1ffe79b9-eb4e-4f00-b42e-9424f1a623e9)

See the example of the Junit testing for checking the stats of enemies with different difficulties:

<img width="522" height="226" alt="snapshot" src="https://github.com/user-attachments/assets/1acd602e-7592-4b73-8275-c25c3ef419e1" />

Unit tests results (available under the pull request to main) can be used to validate that passing of all other tests.



See the gif below for point/score functionality when playing the game. Points are added when enemy killed:
![Untitled](https://github.com/user-attachments/assets/ff05982b-4009-4343-b37b-87e23987597b)


See examples below for JUnit testing of the points functionality. 

PlayerScoreComponent class points testing:
<img width="738" height="718" alt="Screenshot 2025-09-18 at 4 50 16 am" src="https://github.com/user-attachments/assets/1241fad9-7f25-4bbc-96ba-251c275c338b" />
<img width="766" height="352" alt="Screenshot 2025-09-18 at 4 50 54 am" src="https://github.com/user-attachments/assets/ae3935af-9125-4dd8-82d5-e12940b3ec02" />

PlayerFactory class points testing:
<img width="746" height="528" alt="Screenshot 2025-09-18 at 4 53 18 am" src="https://github.com/user-attachments/assets/14324d44-9eb1-4d73-9cb2-fe17c5f5948d" />

BossEnemyFactory class points testing below (testing for other enemy factory classes follows an identical approach):
<img width="715" height="357" alt="Screenshot 2025-09-18 at 4 51 39 am" src="https://github.com/user-attachments/assets/3e107fb3-c806-4def-aa77-fddf45242c2d" />

