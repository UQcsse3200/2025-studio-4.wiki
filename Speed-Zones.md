#  Speed Change Waypoint System

## Overview  
The **Speed Change Waypoint System** extends the waypoint mechanism to introduce **speed modifiers** (acceleration and deceleration zones) along the enemy path.  
This system **decouples speed logic** from the primary path waypoints, keeping visual rendering and movement control cleanly separated.  
It replaces the older mixed implementation where speed and path nodes were interleaved.

---

## Key Features

### 1. Structural Decoupling  
- Introduces a dedicated `speedChangeWaypoints` map to store all coordinates that apply speed multipliers.  
- The `keyWaypoints` list now only keeps true turning points and visual markers.  
- Both systems operate independently with no interference.  
> **Source:** `source/core/src/main/com/csse3200/game/areas/MapEditor.java:39`

---

### 2. Unified Path Generation  
- `generateEnemyPath()` now builds both keypoints and speed change points together.  
- Only generates waypoint entities when a coordinate is a **keypoint** or **speed modifier location**.  
- Keeps path visuals and speed control synchronized and efficient.  
> **Source:** `source/core/src/main/com/csse3200/game/areas/MapEditor.java:156–238`

---

### 3. Fast Lookup via Coordinate Indexing  
- Each coordinate is stored in `"x,y"` string form for O(1) lookup in a `HashMap`.  
- Enemies check their current position against this map to determine if a `SpeedWaypointComponent` applies.  
```java
speedChangeWaypoints.put("6,6", 0.5f);   // Slow zone
speedChangeWaypoints.put("10,12", 2.0f); // Speed boost
