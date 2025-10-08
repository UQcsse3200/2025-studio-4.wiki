# Sprint 3 Unit test
# Test1 — Speed Waypoint Slowdown Verification
## Overview

In multi-lane tower defense layouts, a reliable second enemy lane is essential for difficulty scaling and path-based strategy. This visual test documents and validates the creation of the **second path** in **Map 2** by `MapEditor2.generateEnemyPath()`. The test ensures that both a vertical and a horizontal segment of the lane are generated and registered as **invalid placement tiles**, preventing tower placement on the enemy route while keeping buildable areas intact.

## Context

* **System Under Test:** `MapEditor2` (areas2/MapTwo)
* **Primary API:** `generateEnemyPath()`
* **Verification Points:** Entries in `invalidTiles` for lane geometry
* **Why It Matters:** Guarantees correct multi-lane geometry, synchronized with placement rules and visuals

## Test Setup

* Create a `TiledMap` with a `TiledMapTileLayer` named **`base-layer`** (40×40 tiles, 32px each).
* Mock `TerrainComponent2` to return this map.
* Instantiate `MapEditor2` with the mocked terrain and a dummy `player` entity.
* Call `mapEditor2.generateEnemyPath()` and capture `mapEditor2.getInvalidTiles()`.

## What This Fix/Check Covers

* The second lane is generated consistently every run.
* Tile coordinates for critical segments are **present** and **correctly keyed** in `invalidTiles`.
* Placement systems will treat these path tiles as **blocked** for towers.

## Expected Geometry (Key Assertions)

* **Vertical segment** at key: `"33,15"` → `GridPoint2(33, 15)`
* **Horizontal segment** at key: `"22,27"` → `GridPoint2(22, 27)`

## Visual Comparison

**Before (Potential Issue):**

* Second path missing or partially emitted.
* Towers may be placeable on what should be enemy tiles.
* Inconsistent path highlights and invalid overlays.

*image*

**After (Validated):**

* Vertical lane segment visible along x=33 (y≈15 range).
* Horizontal lane segment visible along y=27 (x≈22 range).
* Build overlay correctly marks both segments as **invalid**.

*image*

## Root Cause (When This Breaks)

* Lane emission logic not mirroring primary path rules.
* `invalidTiles` not populated for the second lane’s turns/segments.
* Layer naming or dimension assumptions causing silent no-ops.

## Test Summary

**Status:** ✅ **PASSED – Second lane correctly generated**
`generateEnemyPath()` now emits both vertical and horizontal segments for the second lane, and `invalidTiles` contains the expected keys (`"33,15"` and `"22,27"`). Visual and placement systems align with the lane geometry, preventing erroneous tower placement on enemy paths.

---

# Test2 — Speed Waypoint Slowdown Verification

## Overview

Speed-based waypoints enable fine-grained pacing and difficulty tuning by **slowing enemies within localized zones**. This visual test validates that a **Grunt** entering a `SpeedWaypointComponent` zone correctly **reduces movement speed** and that the waypoint’s speed modifier integrates with the enemy’s `WaypointComponent`.

## Context

* **System Under Test:** `GruntEnemyFactory`, `WaypointComponent`, `SpeedWaypointComponent`
* **Primary Scenario:** Enemy spawns with a path containing a **slow waypoint**
* **Why It Matters:** Ensures encounter pacing, supports map-specific slow zones, and validates future balance work

## Test Setup

* Register core services (`InputService`, `PhysicsService`, `RenderService`, `ResourceService`).
* Load baseline textures (basement, grunt, boss, drone, tank).
* Reset `GruntEnemyFactory` to defaults to avoid cross-test contamination.
* Create a **slow waypoint** entity with `SpeedWaypointComponent(0.5f)` and add it to the path list.
* Create `player` via `PlayerFactory.createPlayer()`.
* Build a **Grunt** via `GruntEnemyFactory.createGruntEnemy(waypoints, player, Difficulty.EASY)`.

## What This Fix/Check Covers

* `WaypointComponent` is attached and **not null**.
* The slow modifier is applied to the grunt’s base speed resulting in the **expected vector**.
* Confirms integration path: `SpeedWaypointComponent` → `WaypointComponent` → effective movement speed.

## Expected Behaviour (Key Assertion)

* **Expected speed:** `Vector2(0.4f, 0.4f)` while within the slow waypoint.
* **Interpretation:** With a `0.5f` modifier in the slow zone, the grunt’s **effective** speed equals half of the factory’s tuned baseline for this difficulty context.

## Visual Comparison

**Before (Potential Issue):**

* Grunt ignores slow zones; moves at default lane speed throughout.
* Crowd control design (slows, choke points) ineffective.
* Timing-critical defenses (e.g., projectile cadence) misaligned.


**After (Validated):**

* Grunt visibly slows upon reaching the slow waypoint area (consistent step/frame delta).
* Speed reverts when leaving the zone (handled by the absence of `SpeedWaypointComponent`).
* Encounter pacing matches design expectations.


## Root Cause (When This Breaks)

* Speed modifier not read/applied by `WaypointComponent`.
* Incorrect stacking/overwrite order when multiple modifiers exist.
* Factory defaults not reset between tests, causing drift in expected speed.

## Test Summary

**Status:** **PASSED – Slow zone applied correctly**
With `SpeedWaypointComponent(0.5f)` present, the grunt’s `WaypointComponent` reports `Vector2(0.4f, 0.4f)`. This confirms proper **in-zone slowing** and implicit **post-zone restoration** to the factory default, preserving intended pacing and strategic counter-play on maps with slow areas.

---

## Appendix — Code References

* `MapEditor2Test.generateEnemyPath_createsSecondPath`
* `EnemySpeedWaypointTest.gruntEnemySlowsDownAtSpeedWaypoint`

# Sprint 3 Visible test
[Sprint 3 - Enemy path visible test](https://github.com/UQcsse3200/2025-studio-4/wiki/map3testVIS1)

[Sprint 3 - Tower placement visible test](https://github.com/UQcsse3200/2025-studio-4/wiki/map3testVIS2)

