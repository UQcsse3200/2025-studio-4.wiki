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
### Test Case 1: BugFixesValidation
Objective: To validate that previously identified enemy bugs have been fixed and enemy behavior is reliable and consistent across different gameplay scenarios.

Steps:

1. Review the list of bugs identified in Sprint 1 and Sprint 2.
2. Create regression test cases for each previously reported bug.
3. Execute each test case in a development environment.
4. Assert that the bug no longer occurs and the fix does not introduce new issues.

### Test Case 2: MultipleConsecutiveWaves
Objective: To validate that the wave system correctly handles multiple consecutive waves of enemies.

Steps:

1. Create a unit test class for wave management.
2. Configure a level with multiple consecutive waves.
3. Simulate the completion of one wave and the start of the next.
4. Assert that waves spawn in the correct sequence without overlap or gaps.
5. Launch the game and observe visually that consecutive waves appear as expected.

### Test Case 3: ParallelWaveSpawning
Objective: To validate that the wave system can handle multiple parallel waves of enemies spawning simultaneously.

Steps:

1. Create a unit test class for parallel wave spawning.
2. Configure a level with parallel waves set to spawn at the same time.
3. Initiate the parallel wave spawn event.
4. Assert that enemies from different waves spawn simultaneously without conflicts.
5. Launch the game and observe visually that parallel waves appear correctly.

### Test Case 4: UniqueMovementPatterns
Objective: To validate that different enemy types exhibit unique movement patterns as designed.

Steps:

1. Create a unit test class for enemy movement behaviours.
2. Instantiate different enemy types with unique movement patterns (e.g., zigzag, straight line, circular).
3. Simulate movement over time and track position changes.
4. Assert that each enemy type follows its designated movement pattern correctly.
5. Launch the game and observe visually that movement patterns are distinct and function as expected.

### Test Case 5: UniqueAttackStyles
Objective: To validate that different enemy types have unique attack styles and behaviours.

Steps:

1. Create a unit test class for enemy attack mechanics.
2. Instantiate enemy types with different attack styles (e.g., ranged, melee, area-of-effect).
3. Simulate attack scenarios against targets.
4. Assert that each enemy executes its unique attack style correctly with appropriate damage and range.
5. Launch the game and observe visually that attack animations and effects match the intended styles.

### Test Case 6: EnemyAnimationStates
Objective: To validate that enemies display correct animations for different states (idle, attacking, damaged, defeated).

Steps:

1. Launch the game in a development environment.
2. Spawn enemies and trigger different state changes.
3. Observe that idle animations play when enemies are not engaged.
4. Trigger attack behaviour and verify attack animations play correctly.
5. Deal damage to enemies and verify damaged animations display.
6. Reduce enemy health to zero and verify defeated animations play before removal.
7. Assert visually that all animations are smooth, clear, and provide appropriate visual feedback.

### Test Case 7: AnimationStateTransitions
Objective: To validate that transitions between different enemy animation states are smooth and occur at the correct times.

Steps:

1. Create a unit test class for animation state management.
2. Instantiate an enemy and trigger state changes (idle → attacking, attacking → damaged, damaged → defeated).
3. Assert that state transitions occur without delay or stuttering.
4. Launch the game and observe visually that animation transitions are fluid and logical.

### Test Case 8: ComplexEnemyMechanics
Objective: To validate that enemies with complex mechanics (unique resistances, special movement patterns, and attack styles) function correctly together without conflicts.

Steps:

1. Create a unit test class for complex enemy interactions.
2. Instantiate enemies with multiple unique mechanics active simultaneously.
3. Simulate gameplay scenarios where these mechanics interact (e.g., enemy with unique movement being attacked by towers with different damage types).
4. Assert that all mechanics function independently and correctly without interference.
5. Launch the game and observe visually that complex enemy behaviours work harmoniously during gameplay.

### Test Case 9: WaveSystemFlexibility
Objective: To validate that the wave system enables flexible level design with various wave configurations.

Steps:

1. Create multiple level configurations with different wave patterns (consecutive only, parallel only, mixed consecutive and parallel).
2. Load each configuration and initiate wave spawning.
3. Assert that the wave system correctly interprets and executes each configuration.
4. Verify that wave timing, enemy counts, and spawn locations match the level design specifications.

### Test Case 10: EnemyBehaviorConsistency
Objective: To validate that enemy behaviour remains consistent across different difficulty levels and gameplay scenarios after bug fixes.

Steps:

1. Create a unit test class for behaviour consistency.
2. Configure multiple test scenarios with different difficulties, enemy counts, and map layouts.
3. Execute the same enemy behaviours across all scenarios.
4. Assert that enemies behave consistently and predictably in all cases, with only intended stat differences based on difficulty.


## Sprint 4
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

### Sprint 2
See the gif below to observe the enemies following the path on the map and the currency increasing with each enemy killed (note: the file size requirements of Github lead to this gif being extremely compressed):  

![Screen Recording 2025-09-17 at 10 06 49](https://github.com/user-attachments/assets/1ffe79b9-eb4e-4f00-b42e-9424f1a623e9)

Unit tests results (available under the pull request to main) can be used to validate that passing of all other tests.



See the gif below for point/score functionality when playing the game. Points are added when enemy killed:  

![Untitled](https://github.com/user-attachments/assets/ff05982b-4009-4343-b37b-87e23987597b)

### Sprint 3


