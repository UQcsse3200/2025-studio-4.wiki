# Overview
This test plan focuses on the ability to use the hero select screen, place towers with the engineer and upgrade the samurai and engineer
# 1. Testable Features
## 1.1 Engineer Tests
### 1.1.1 AutoDespawnOnDeathComponentTest
- **Objective:** Tests that the component disposes the entity exactly once upon receiving any death-related event and safely ignores non-death or false death triggers.
- **Tests:**
> - **testDisposeCalledOnceOnDeath:** Ensures that when a death event is triggered, the entity is disposed exactly once.
> - **testDisposeOnceWhenMultipleDeathSignals:** Ensures that even if multiple death-related events occur, the entity is only disposed once, with no further interactions on repeated events.
> - **testNoDisposeWhenSetDeadFalse:** Ensures that when setDead = false, the entity is not disposed, confirming proper filtering of non-death signals.

### 1.1.2 CurrencyGeneratorComponentTest
- **Objective:** Tests that the component correctly generates currency for its owner at fixed time intervals, properly handles missing dependencies (owner or manager), and continues functioning over multiple cycles.
- **Tests:**
> - **generatesOnlyAfterInterval_accumulatesDt:** Ensures that the component accumulates delta time and only generates currency once the full interval has elapsed. Verifies no currency is generated prematurely and that the owner’s CurrencyManagerComponent is accessed correctly.
> - **resolvesOwnerFromOwnerComponent_whenOwnerNull:** Ensures that if the component’s owner is initially null, it successfully resolves the owner through the attached OwnerComponent and generates currency for that resolved entity.
> - **skipWhenOwnerMissing:** Ensures that when neither an explicit owner nor an OwnerComponent is present, the component safely skips generation without throwing exceptions.
> - **skipWhenCurrencyManagerMissing:** Ensures that if the owner lacks a CurrencyManagerComponent, the component does not attempt to add currency and avoids crashes or errors.
> - **generateMultipleCycles:** Ensures that when the game time advances through multiple full intervals, the component correctly triggers currency generation multiple times according to the elapsed time.

### 1.1.3 EngineerSummonComponentTest
- **Objective:** Tests that the engineer’s summoning ability properly integrates with the input system and placement controller, correctly handles cooldowns, and enforces limits on active summons.
- **Tests:**
> - **registersInputProcessorOnCreate:** Ensures that upon creation, the component registers its input listener with the InputMultiplexer at index 0 so it can receive summon commands.
> - **summonTriggersPlacementController:** Ensures that when the summon key (e.g., mouse click or specific input) is pressed, the component triggers the SimplePlacementController to begin the placement process.
> - **respectsCooldownBetweenSummons:** Ensures that once a summon is performed, the component enforces a cooldown before allowing another summon to occur.
> - **enforcesMaxAliveLimit:** Ensures that when the maximum number of summoned entities are already active, additional summon attempts are ignored until one despawns.
> - detachesInputProcessorOnDispose:** Ensures that when the component is removed or the entity is disposed, it correctly removes its input listener from the InputMultiplexer, preventing leaks or stale input handling.

### 1.1.4 FourWayCycleComponentTest
- **Objective:** Ensures that the FourWayCycleComponent correctly cycles turret attack directions at fixed time intervals and initializes to the nearest cardinal direction.
- **Tests:**
> - **create_setsInitialDirection_toNearestCardinal:** Verifies that when the component is created, the initial direction snaps to the nearest of the four cardinal directions and applies it to the TurretAttackComponent.
> - **update_doesNotSwitch_beforeinterval:** Ensures the turret does not change direction before the specified interval time has fully elapsed.
> - **update_switchesInOrder_onEachInterval:** Verifies that the component correctly cycles through the four directions (Up → Right → Down → Left) in order after each interval passes.
> - **nullInitialDir_defaultsToUp:** Confirms that if no initial direction is provided, the component defaults to facing “Up”.
> - **accumulativeDt_triggersSwitch_whenSumReachesInterval:** Ensures that the component correctly accumulates delta time across multiple frames and only switches direction when the sum reaches the defined interval.

### 1.1.5 OwnerComponentTest
- **Objective:** Tests that the OwnerComponent correctly stores and retrieves the entity that owns another entity, including when null.
- **Tests:**
> - **returnsSameOwnerReference:** Ensures that getOwner() returns the exact same reference passed into the constructor.
> - **allowsNullOwner:** Confirms that the component safely allows a null owner reference and returns null when requested.

### 1.1.6 TurretAttackComponentTest
- **Objective:** Verifies that the TurretAttackComponent correctly fires projectiles based on direction, cooldown timing, and host entity positioning.
- **Tests:**
> - **firesOnce_usesCenterAndRegisters:** Ensures that when the component fires, it spawns a projectile from the entity’s center position, registers it with the EntityService, and applies correct direction, damage, and texture parameters.
> - **cooldown_blocksUntilNextFrame_thenFiresAgain:** Verifies that the component respects its cooldown timer, blocking firing until the cooldown has elapsed, then allowing another shot.
> - **fallsBackToPosPlusHalfScale_whenCenterUnavailable:** Confirms that if getCenterPosition() returns null, the projectile’s origin defaults to the entity’s position plus half its scale.
> - **setDirection_normalizesAndAffectsNextShot:** Ensures that calling setDirection() normalizes the new direction vector and that the updated direction affects the next projectile fired after the cooldown expires.

## 1.2 Samurai Tests
### 1.2.1 AttackOnContactIfAttackingTest
- **Objective:** Tests that the AttackOnContactIfAttacking component applies damage correctly when the host entity is attacking and respects per-target cooldowns.
- **Tests:**
> - **noDamage_whenNotAttacking:** Ensures that if the host entity is not currently attacking, collisions with targets do not apply any damage.
> - **dealsDamage_onlyWhenAttacking_andRespectsCooldown:** Ensures that damage is applied only when the host entity is attacking and that repeated collisions within the per-target cooldown period do not deal additional damage. Also verifies that damage can be applied again after the cooldown has elapsed.

### 1.2.2 SamuraiSpinAttackComponentTest
- **Objective:** Tests that the SamuraiSpinAttackComponent correctly registers the sword entity, installs input adapters for key bindings, and disposes resources when no longer needed.
- **Tests:** 
> - **create_registersSword_andInstallsAdapter_andKeyBindingsWork:** Ensures that when the component is created, the sword entity is created and registered with the Entity Service, an InputMultiplexer adapter is installed to capture input and key bindings NUM_1, NUM_2, and NUM_3 trigger the appropriate sword actions.
> - **dispose_removesAdapter_andDisposesSword:** Ensures that when the component is disposed, the input adapter is removed, so key presses are no longer consumed and the sword entity is disposed properly to free resources

### 1.2.3 SwordAppearanceComponentTest
- **Objective:** Tests that the SwordAppearanceComponent correctly applies sword textures based on level while preserving the sword’s rotation.
- **Tests:**
> - **create_appliesLevel1Texture_andPreservesRotation:** Ensures that when the component is created, the level-1 sword texture is applied and the sword’s current rotation is preserved.
> - **applySwordTextureForLevel_setsNthTexture_andPreservesRotation:** Ensures that applying a specific sword level explicitly sets the correct texture for that level while preserving the sword’s current rotation.
> - **applySwordTextureForLevel_outOfRange_fallsBackToDefault:** Ensures that if an out-of-range level is requested, the component falls back to the default sword texture defined in the configuration, while still preserving the sword’s rotation.

### 1.2.4 SwordJabPhysicsComponentTest
- **Objective:** Tests that the SwordJabPhysicsComponent correctly handles jabs, sweeps, spins, and updates sword physics and visual rotation.
- **Tests:**
> - **create_requiresPhysicsComponent:** Ensures that the component cannot be created without a PhysicsComponent on the sword entity; throws IllegalStateException.
> - **jab_towards_updatesAngle_and_entersCooldown:** Ensures that triggering a jab toward a target updates the sword angle, animates the jab over its duration, and enforces cooldowns before the next jab can be triggered.
> - **sweep_direction_is_decided_by_delta_with_facing:** Ensures that sweeping toward a target sets the correct sweep direction (+1 or -1) relative to the sword’s current facing angle.
> - **spin_full_turn_updates_facing_at_end:** Ensures that triggering a spin rotates the sword over the specified duration, applies the full turn, and updates the facing angle correctly.
> - **update_synchronizes_transform_and_visual_rotation:** Ensures that during idle or active updates, the sword’s physics body transform and visual rotation are correctly synchronized with the component’s current state.

### 1.2.5 SwordLevelSyncComponentTest
- **Objective:** Tests that the SwordLevelSyncComponent correctly synchronizes sword level with the CombatStatsComponent attack value.
- **Tests:**
> - **create_appliesLevel1_fromConfig:** Ensures that when the component is created, the level-1 damage from the configuration is applied to the sword’s CombatStatsComponent.
> - **create_usesFallback_whenArrayEmpty:** Ensures that if the configuration’s damage array is empty or null, the component falls back to the current CombatStatsComponent base attack value.
> - **applyForLevel_setsCorrectValue_andClampsOutOfRange:** Ensures that invoking applyForLevel(level) sets the correct damage from the configuration array and clamps any out-of-range level to the last value in the array.
> - **noStats_componentDoesNothing:** Ensures that if the sword entity lacks a CombatStatsComponent, the component does not crash or attempt to modify nonexistent stats.

# 2. Non-testable Features
## 2.1 SamuraiSpinAttackComponent
Controls the Samurai’s spin attack (continuous rotation around the hero), including angular velocity, collision window, and damage application. Because of the rotation, sprite angle sync, and collision checks depend on the render/physics loop, this is not suited to pure JUnit. The correct behaviour can be verified by triggering a spin where it is seen that the sword moves in a consistent arc with one pop-up per hit, stopping the spin halts hits and visuals.

## 2.2 SamuraiJabComponent
Implements the Samurai’s mouse-directed sword jab (short burst towards the cursor), including orientation, movement impulse, hit detection, and recovery. Timing and direction are tied to the frame update and physics loop, making headless unit tests unreliable. The correct behaviour can be verified by moving the mouse around the hero and triggering the jab. The sword will point towards the cursor and move out and back in. Enemies that touch the sword take damage (shown by the visual created), attacks respect the cooldown and enemies do not take damage if the sword misses them.

## 2.3 EngineerSummonComponent
Handles engineer summons placement and lifecycle. Pressing 1 (wall), 2 (turret), or 3 (currency bot) enters placement mode with a ghost preview. Summons can be placed on path tiles only, cannot overlap existing summons, and contribute to an on-screen alive/max counter. Enemies can damage and destroy summons; upon death, the entity is removed and the counter decrements. This behaviour depends on LibGDX input routing, tile hit-testing, and Box2D/physics; thus it is not feasible to validate end-to-end with headless JUnit. However, the correct behaviour can be verified as the towers can only be placed on the path, the HUD updates correctly and the towers are removed from the game when destroyed. This behaviour can be seen [here](https://youtu.be/vp2qlSBmGvY).

## 2.4 UpgradeMenuDisplay
Manages the hero upgrade and selection menu, including displaying available heroes, handling mouse click interactions, and updating unlock status using the player’s star currency. When the player clicks on a locked hero card, the required amount of star currency is deducted, and the hero becomes unlocked. The selected hero is then unlocked, and upon confirmation, the game starts with the newly unlocked and selected hero
This currency deduction and UI interaction rely on LibGDX’s rendering and input systems, which cannot be effectively simulated in a JUnit test environment, however, the behaviour can be demonstrated in this video [here](https://youtu.be/mOkWBTVa4PU).