# Overview
This test plan focuses on the core functionality of the hero attack system, including rotation, firing, projectile lifecycle and collision-based destruction. Testing covers unit tests, integration tests and visual/manual checks to ensure the in-game functionality is both correct and observable.
# 1. Testable Features
## 1.1 ProjectileComponent
- **Objective:** Ensure the projectile initialises and moves in the correct direction
- **Tests:**
> - **create_appliesVelocityToBody():** Ensures the projectile moves at the correct speed
> - **expires_triggersStopPhysicsAndDestroy():** Validates that the projectile disappears once its lifetime reaches 0
> - **expires_withoutPhysics_isSafe():** Verifies that even without a PhysicsComponent, the projectile disappears 
## 1.2 DestroyOnHitComponent
- **Objective:** Ensure that projectiles are destroyed once making contact with an Enemy
- **Tests:**
> - **destroysOnTargetLayer:** Ensures that when a collision occurs with an Enemy, the projectile is disappears
> - **doesNothingOnNonTargetLayer:** Validates that collisions with non-Enemies are ignored
> - **ignoresIfNotOurFixture:** Verifies that the projectile does not disappear if a collision between two entities not including itself occurs
# 2. Non-testable Features
## 2.1 HeroPlacementComponent
- To demonstrate hero placement behaviour, right-clicking on the map will show a transparent ghost hero. The player can then left-click on the tile to confirm placement, or press ESC to cancel. This interaction flow cannot be easily unit tested, but can be visually verified during gameplay.
## 2.2 DamagePopupComponent
- Controls the UI animation of floating damage numbers (spawn position, upward movement, fade-out, and removal). The animation timeline depends on the rendering loop and cannot be reliably unit tested. Manual verification: when a projectile hits an enemy, check that the damage number appears above the enemy’s head, floats upward at the expected speed/duration, fades out smoothly, and does not conflict with other UI layers.
## 2.3 HeroTurretAttackComponent
- Ensures that projectiles are spawned at the correct rate and that the hero is always following the mouse. Manual verification: [this video](https://cdn.discordapp.com/attachments/1393035007358009387/1412750917635145748/IMG_7461.mov?ex=68ba1712&is=68b8c592&hm=5bd810907732e846fbcce0b4959093ea842f71e2df13df3f648304ac5b2054d6&) in the Discord shows the hero rotating to follow the mouse pointer and the projectiles firing at the specified rate
