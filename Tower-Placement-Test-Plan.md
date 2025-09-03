# Test Plan – Sprint 1

## Overview
This test plan covers the core tower features for Sprint 1 of the tower defense game. Testing includes unit tests, integration tests, and visual/manual checks to ensure correct functionality of the tower system.

---

## 1. Core Tower Features

### 1.1 Base Tower Entity
- **Objective:** Verify that the base tower entity can be created in the ECS and appears in the game.  
- **Test Method:**  
  - Unit test: Confirm entity creation.  
  - Visual check: Ensure the tower appears in-game.  

### 1.2 TowerStatsComponent
- **Objective:** Ensure towers have the correct stats including damage, range, attack speed, cost, and upgrade potential.  
- **Test Method:**  
  - Unit test: Validate stats values against `tower.json` configuration.  

### 1.3 Tower States (Idle, Targeting, Attacking)
- **Objective:** Confirm towers switch between idle, targeting, and attacking states correctly.  
- **Test Method:**  
  - Unit test: Test state transitions programmatically.  
  - Visual check: Observe attack animations and targeting behavior in-game.  

### 1.4 Tower Placement Logic
- **Objective:** Ensure towers can only be placed in valid zones, do not block robot paths, and deduct currency correctly.  
- **Test Method:**  
  - Integration test: Validate placement rules and pathfinding.  
  - Unit test: Verify currency deduction occurs when a tower is placed.  
  - Visual check: Confirm tower placement restrictions in-game.  

### 1.5 Targeting & Attacking System
- **Objective:** Confirm towers detect enemies within range, target the closest enemy, attack periodically, and apply damage correctly.  
- **Test Method:**  
  - Unit test: Test target selection, attack timing, and damage application.  
  - Integration test: Validate enemy health reduction during attacks.  
  - Visual check: Observe towers attacking enemies in-game.  

### 1.6 Attack Cooldown & Firing System
- **Objective:** Ensure towers respect attack cooldown and only fire when ready.  
- **Test Method:**  
  - Unit test: Verify cooldown logic.  
  - Visual check: Confirm attack rates are consistent in-game.  

### 1.7 Additional Notes
- Use automated unit tests wherever possible.  
- Manual/visual checks should supplement tests for graphical and gameplay features that are difficult to assert programmatically.  
- All tests should reference the `tower.json` configuration for consistency.


<img alt="image" src="https://github.com/user-attachments/assets/37016883-4d94-449f-b461-7280904d5658" />