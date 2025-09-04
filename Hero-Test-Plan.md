# Overview
This test plan focuses on the core functionality of the hero attack system, including rotation, firing, projectile lifecycle and collision-based destruction. Testing covers unit tests, integration tests and visual/manual checks to ensure the in-game functionality is both correct and observable.
# 1.Core Features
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
