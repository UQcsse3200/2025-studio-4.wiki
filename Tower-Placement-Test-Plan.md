# Test Plan
## **Sprint 1**

### Core Tower Features

1. **Base Tower Entity**
   - Test: Verify that the base tower entity is created in the ECS and appears in the game.
   - Method: Unit test (entity creation), visual check (in-game).

2. **TowerStatsComponent**
   - Test: Ensure towers have correct stats (damage, range, attack speed, cost, upgrade potential).
   - Method: Unit test (stats values match `tower.json`).

3. **Tower States (Idle, Targeting, Attacking)**
   - Test: Confirm towers switch between idle, targeting, and attacking states as expected.
   - Method: Unit test (state transitions), visual check (attack animation).

4. **Tower Placement Logic**
   - Test: Towers can only be placed in valid zones, do not block robot paths, and require currency.
   - Method: Integration test (placement rules), unit test (currency deduction), visual check.

5. **Targeting & Attacking System**
   - Test: Towers detect enemies within range, target the closest enemy, attack periodically, and apply damage.
   - Method: Unit test (target selection, attack timing, damage application), integration test (enemy health reduction), visual check.

6. **Attack Cooldown & Firing System**
   - Test: Towers respect attack cooldown and only fire when ready.
   - Method: Unit test (cooldown logic), visual check (attack rate).

### Dependencies
- Valid map spots for placement (integration test with map system)
- Robot entities with health system (integration test with enemy system)
- Currency system for buying/upgrading towers (unit/integration test)

### Milestones
- All features above must pass their respective tests by the milestone dates.
***

***
