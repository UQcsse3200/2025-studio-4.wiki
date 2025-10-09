# Multiple Paths and Enemy Movement Along Key Points

## Overview
`MapEditor2` supplies two enemy routes for the map: a primary path (`keyWaypoints`) and a secondary path (`keyWaypoints2`). When `generateEnemyPath()` runs it:
- clears any existing path data,
- defines and marks both waypoint sequences,
- converts each waypoint into a visible entity and stores it in `waypointList`,
- links every pair of adjacent waypoints with the Bresenham line algorithm to form continuous paths,
- pushes the generated path tiles into the invalid placement set so player structures cannot block enemies.

## Core Data Structures
- `keyWaypoints` / `keyWaypoints2`: store the waypoint sequences for the two routes, using tile-grid coordinates.
- `pathTiles`: records every path tile generated from those waypoints for rendering and collision checks.
- `invalidTiles`: maintains a combined collection of obstacles, terrain, and path tiles that cannot accept placements.
- `waypointList`: mirrors each waypoint as an `Entity`, letting the enemy AI read the patrol route at runtime.

## Waypoint Layout
The primary route enters from the bottom-left, winds through the center, and exits at the top:
- (5,0) → (5,10) → (10,10) → (15,14) → (15,25) → (6,25) → (6,36)

The secondary route starts in the bottom-right, switches direction several times, then merges with the primary route:
- (27,5) → (33,12) → (33,21) → (28,27) → (18,27) → (15,25) → (6,25) → (6,36)

Every waypoint calls `markKeypoint` to place a marker on the `path-layer`, and each is added to `waypointList`, ensuring the runtime enemy movement follows the designed paths.
<img width="600" height="590" alt="屏幕截图 2025-10-08 215546" src="https://github.com/user-attachments/assets/8ff7caae-119b-4548-9f84-9192fa6344ab" />

## Key Functions

### `generateEnemyPath()`
Entry point that resets state, inserts waypoints, invokes the path-connection routines, and finally re-applies waypoint markers so they are not covered by path tiles.

### `connectWaypointsWithPath()` and `connectWaypoints2WithPath()`
Process the primary and secondary waypoint lists respectively. Each method walks consecutive coordinates, calling `generatePathBetweenPoints(start, end)` for every segment. Logging at each stage helps trace the connection flow.

### `generatePathBetweenPoints(GridPoint2 start, GridPoint2 end)`
Implements the Bresenham line algorithm. After computing direction deltas, it advances until reaching the end point. Each step delegates to `markPathTile` to register and render the tile.

### `markPathTile(GridPoint2 pos)`
Uses the `"x,y"` string key to avoid duplicate entries. If the tile is itself a waypoint, it keeps only the logical markers without repainting the waypoint texture. Otherwise it assigns the path texture on `path-layer` and updates the invalid placement set so tower logic does not need extra bookkeeping.

### `getInvalidTiles()`
Merges obstacles, terrain, and path information into a single return value, letting the build phase quickly determine which grid cells are unavailable.

### `markKeypoint(GridPoint2 pos)`
Places the waypoint texture on the `path-layer`, making the route obvious during editing and debugging. It runs after every path generation to maintain the waypoint on top.

## Typical Call Sequence
1. Execute `generateEnemyPath()` during map loading.
2. The enemy spawner reads `waypointList` to determine enemy movement.
3. Building logic queries `getInvalidTiles()` to prevent structures on path tiles.
4. If the scene changes, call `cleanup()` to clear the collections before regenerating.

## Key Code References
- Waypoint definitions: `source/core/src/main/com/csse3200/game/areas2/MapTwo/MapEditor2.java:143`
- Path connection and Bresenham implementation: `source/core/src/main/com/csse3200/game/areas2/MapTwo/MapEditor2.java:245`, `:286`
- Invalid placement aggregation: `source/core/src/main/com/csse3200/game/areas2/MapTwo/MapEditor2.java:371`
- Waypoint rendering: `source/core/src/main/com/csse3200/game/areas2/MapTwo/MapEditor2.java:232`

# UML Diagram
<img width="600" height="829" alt="屏幕截图 2025-10-06 181047" src="https://github.com/user-attachments/assets/7398750f-d2a6-4fd2-8d8e-93fad3bd1f50" />
