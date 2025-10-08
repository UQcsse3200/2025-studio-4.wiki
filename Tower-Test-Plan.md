## Overview
This test plan covers the core tower features for the tower defense game. Testing includes unit tests, integration tests, and visual/manual checks to ensure correct functionality of the tower system.

---

## 1. Test Cases

### 1.1 Tower Placement Test
- **Objective:** Verify that towers spawn correctly at selected grid locations.
- **Test Method:**  
  - Use SimplePlacementController to place a tower.
  - Select tower type: Bone, Dino, or Cavemen.
  - Specify grid coordinates (x, y) for placement.
- **Expected Outcome:** 
  - The tower is created and registered in EntityService.
  - Tower position matches the snapped grid tile coordinates.
  - Ghost tower is removed after placement.


https://github.com/user-attachments/assets/793ab918-b09a-48ee-b170-8d28cc0cac8c



### 1.2 Tower Validity Checks
- **Objective:** Ensure towers cannot be placed on invalid tiles or overlapping other towers. 
- **Test Method:**  
  - Attempt to place a tower on FIXED_PATH tiles.
  - Attempt to place a tower on a tile already occupied by another tower.
- **Expected Outcome:** 
  - Placement is rejected if on path or overlapping
  - placementActive remains true, and ghost tower remains for repositioning.

https://github.com/user-attachments/assets/f1eaaca1-c3d1-40fc-8e08-a393cf5eb4c9



### 1.3 Tower Currency Check
- **Objective:** Verify that a tower can only be placed if the player has enough currency. 
- **Test Method:**  
  - Set player currency lower than tower cost.
  - Attempt to place Bone/Dino/Cavemen tower.
- **Expected Outcome:**
  - Tower is not placed
  - Player currency remains unchanged

https://github.com/user-attachments/assets/c99b4ad3-51dc-498c-9fda-ffdc24df7dc5



### 1.4 Tower Attack Functionality
- **Objective:** Confirm that towers attack enemies correctly.
- **Test Method:**  
  - Spawn a tower using TowerFactory.
  - Spawn a dummy enemy within tower range.
  - Update tower component via update().
- **Expected Outcome:**
  - Tower fires a projectile toward the enemy.
  - Projectile uses the correct texture (bone, fireball, zap).
  - Projectile damage matches tower stats.
  - Attack timer resets after firing.


### 1.5 Tower Head Rotation
- **Objective:** Ensure that towers with heads rotate to face targets correctly. 
- **Test Method:**  
  - Spawn a tower with a head entity.
  - Spawn an enemy at a non-aligned angle.
  - Call update() on the tower. 
- **Expected Outcome:**
  - Head entity rotates toward the target direction.
  - Projectile is fired in the rotated direction.

### 1.6 Tower Stats Test
- **Objective:** Ensure towers respect their stats.
- **Test Method:**  
  - Spawn a tower with a dummy enemy in range.
  - Call update() multiple times .
- **Expected Outcome:**
  - The tower fires at the enemy only once per cooldown interval.
  - Attack timer increments correctly between shots.
  - Check damage is matching the respective tower

### 1.7 Multiple Towers Independent Test
- **Objective:** Ensure multiple towers operate independently.
- **Test Method:**  
  - Place Bone, Dino, and Cavemen towers on different tiles.
  - Spawn multiple enemies in different positions.
- **Expected Outcome:**
  - Each tower attacks only enemies in its range.
  - Each tower’s projectiles have correct type, speed, and lifetime.
  - Towers maintain independent attack timers.

### 1.8 Ghost Tower Cancel Test
- **Objective:** Validate that cancelling tower placement works.
- **Test Method:**  
  - Begin tower placement (startPlacement).
  - Call cancelPlacement().
- **Expected Outcome:**
  - Ghost tower is removed.
  - placementActive and needRelease flags are false.
  - Player can reattempt tower placement.

### 1.9 Tower upgrade test
- **Objective:** Validate that tower upgrades works
- **Test Method:**  
  - Select tower that has already been placed
  - For each upgrade path press upgrade button 
- **Expected Outcome:**
  - Currency should be reduced from player for the specific upgrade cost
  - Given the specific upgrade path (damage, speed or range) the towers' stats should be increased respectively

### Example Visual Check for above tiles:
https://github.com/user-attachments/assets/0845a2aa-de83-4628-af05-02f4be4a29ac

As seen above all test cases are working:
- Towers only allowed to be placed on valid towers
- Currency corrrectly deducted when placing and upgrading towers
- Towers stats increased when upgraded
- All towers are indepedant of each other
- Animation is working as expected as the towers rotate and shoot projectiles