# Map2 (Ascent) Wiki

## Map Overview
Map2 is the second selectable level and is implemented by the `ForestGameArea2` scene inside `areas2/MapTwo`. It loads a larger 39×39 orthogonal tile grid where each tile covers 0.5 world units, stretching the playable space to roughly 19.5×19.5 world units. The background is rendered from `images/mmap2.png`, while the scene coordinates the oversized home base, extended enemy routes, camera presets, and wave orchestration unique to this map.

## Generation Pipeline
1. **Load assets**: `ForestGameArea2.create()` calls `loadAssets()` so the required atlases, sound effects, and music are available before any entities are instantiated.
2. **Build UI and controllers**: A UI entity is spawned with `GameAreaDisplay`, `TowerHotbarDisplay`, and `SimplePlacementController` to expose level information, tower selection, and placement input. A separate entity equips `CameraZoomDragComponent` so the player can pan and zoom.
3. **Preconfigure the camera**: The scene immediately sets the orthographic camera zoom to `1.69f`, then offsets it upward and to the right (roughly 1.5 world units each way) to frame the mid section of the larger map before gameplay begins.
4. **Lay out terrain**: `spawnTerrain()` invokes `TerrainFactory2.createTerrain(TerrainType.MAP_TWO)`, wrapping `mmap2.png` inside a `TerrainComponent2`. Once mounted, four invisible walls (`ObstacleFactory.createWall`) seal the map edges to keep physics bodies within bounds.
5. **Spawn the home base**: `spawnPlayer()` creates the base entity with `PlayerFactory.createPlayer("images/homebase2.png", 3f)`, ensuring a `CurrencyManagerComponent` is attached, and positions it at tile `(5, 34)` (near the top-left quadrant).
6. **Initialize the map editor**: A `MapEditor2` instance immediately runs `generateEnemyPath()`, building two waypoint chains, connecting them with path tiles, and recording every crystal, snow tree, snow field, and path cell as invalid placement. All waypoints are stored in `waypointList` for the enemy factories.
7. **Place static obstacles**: `registerBarrierAndSpawn()` and `registerSnowTreeAndSpawn()` add crystal and snow-tree obstacles at their preconfigured coordinates and feed those tiles back into `MapEditor2` for consistency.

## Map Size and Coordinate System
- **Tile size**: `TerrainFactory2` defines `MAP_SIZE = 39 × 39` with `tileWorldSize = 0.5`
- **Origin**: Grid `(0, 0)` is the bottom-left tile. `terrain.tileToWorldPosition()` multiplies grid coordinates by `tileWorldSize` in orthogonal mode, matching LibGDX conventions.
- **Boundary walls**: Four `ObstacleFactory.createWall` entities are auto-generated along the perimeter with a wall thickness of 0.1 world units to prevent entities from leaving the map.
<img width="600" height="600" alt="mmap2" src="https://github.com/user-attachments/assets/d3645421-ce66-411e-9b5d-bedd946b28a2" />
<img width="600" height="600" alt="homebase2" src="https://github.com/user-attachments/assets/6f1a2582-bcd7-4887-a3a1-9dc3cfe5944b" />


## Enemy Path and Waves
- **Waypoint chains**: The primary chain runs `(5,0) → (5,10) → (10,10) → (15,14) → (15,25) → (5,25) → (5,32)`, while the extended branch adds `(28,6) → (33,12) → (33,21) → (28,27) → (18,27)` before rejoining at `(15,25)`. `MapEditor2` connects every adjacent pair with Bresenham-style straight lines, paints the resulting path layer, and leaves key points highlighted with `path_keypoint.png`.
- **Waypoint exports**: Each key point spawns a lightweight entity and enters `mapEditor.waypointList`, which `DroneEnemyFactory`, `GruntEnemyFactory`, `TankEnemyFactory`, and `BossEnemyFactory` consume for movement logic.
- **Wave spawning**: `startEnemyWave()` mirrors Map1’s counts (`NUM_DRONES = 5`, `NUM_GRUNTS = 3`, `NUM_TANKS = 2`, `NUM_BOSSES = 1`, `NUM_DIVIDERS = 1`) and also copies totals into the original `ForestGameArea` counters to keep shared UI logic consistent. Every enemy still spawns from tile `(0, 10)` at the configured `spawnDelay`. Divider spawning is currently disabled with a log message because `DividerEnemyFactory` expects the original `GameArea` type.

## Placement, Interaction, and Restrictions
- `MapEditor2.getInvalidTiles()` aggregates barrier, snow-tree, snow-field, and path tiles into one blacklist. Because `SimplePlacementController.setMapEditor` is not wired to `MapEditor2`, placement validity relies on internal refreshes and may need adapter code for full parity with Map1.
- Real-time placement highlighting and hero placement are currently inactive on Map2—the `MapHighlighter` and `HeroPlacementComponent` integrations remain commented out until compatible variants for `TerrainComponent2` and `MapEditor2` are implemented.
- Tower upgrades stay available through `TowerUpgradeMenu`, and the player can still pan/zoom via `CameraZoomDragComponent`.

## Asset Dependencies
- Terrain base: `images/mmap2.png`
- Path texture: `images/path.png`
- Path key points: `images/path_keypoint.png`
- Home base sprite: `images/homebase2.png`
- Audio: `sounds/homebase_hit_sound.mp3` as the event sound effect

# UML Diagram
<img width="1002" height="1070" alt="image" src="https://github.com/user-attachments/assets/493b7edc-73b8-4f0a-ae52-0b7460676f42" />
