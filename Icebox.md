# Map1 (Icebox) Wiki

## Map Overview
Map1 is the default level showcased in the `MapSelectionDisplay` menu and maps directly to the `ForestGameArea` class. The terrain uses a 32×32 grid where each tile occupies 0.5 world units; the background is a single `images/mmap.png` texture that spans the entire 16×16 world-unit orthogonal play space. The same scene orchestrates the player base, hero deployment, enemy waves, and static obstacles.

## Generation Pipeline
1. **Load assets**: `ForestGameArea.create()` preloads terrain, unit, art, and audio resources through the `ResourceService` before any entities are instantiated.
2. **Build UI and controllers**: The scene registers a `GameAreaDisplay`, `TowerHotbarDisplay`, and `SimplePlacementController` entity to expose the area name, tower hotbar, and placement input logic.
3. **Lay out terrain**: `spawnTerrain()` calls `TerrainFactory.createTerrain(TerrainType.FOREST_DEMO)`, which wraps `mmap.png` inside a `TerrainComponent` and spawns invisible physics walls (`ObstacleFactory.createWall`) around the border.
4. **Spawn the player base**: `spawnPlayer()` creates a base entity with a scale factor of 2.0 via `PlayerFactory.createPlayer`, anchors it at tile `(30, 6)`, and guarantees a `CurrencyManagerComponent` is attached.
5. **Initialize the map editor**: Immediately after the base is created, a `MapEditor` instance runs `generateEnemyPath()`, adding a path layer, key points, and snow exclusions to the terrain while populating `waypointList` for enemy AI.
6. **Place static obstacles**: `registerBarrierAndSpawn` and `registerSnowTreeAndSpawn` spawn crystal barriers and snow trees at predefined coordinates and relay those coordinates to the `MapEditor` so they are treated as blocked tiles.

## Map Size and Coordinate System
- **Tile size**: `TerrainFactory` fixes the map at 32×32 tiles with `tileWorldSize = 0.5`, so the playable area spans 16×16 world units.
- **Origin**: The grid origin `(0,0)` sits at the bottom-left, matching LibGDX standards; `terrain.tileToWorldPosition()` multiplies grid coordinates by `tileWorldSize` in orthogonal mode.
- **Boundary walls**: Four static walls with a thickness of 0.1 world units are generated automatically along the map edges to keep entities inside the play space.
<img width="600" height="600" alt="修改图片风格" src="https://github.com/user-attachments/assets/18812ffb-a717-4351-9075-1ab0b8ab306f" />
<img width="600" height="600" alt="homebase1" src="https://github.com/user-attachments/assets/b6da9416-6806-46b9-92f1-94c4b4b9f1f9" />



## Static Obstacle Layout
- **Crystal barriers** (`ObstacleFactory.createBarrier`, using `images/crystal.png`):
  `(27,9), (28,9), (29,9), (30,9), (31,9), (26,3), (27,3), (28,3), (29,3), (5,24), (8,20), (8,15), (5,17), (11,14), (3,18), (7,25), (2,15), (6,29)`.
- **Snow trees** (`ObstacleFactory.createSnowTree`, using `images/snowtree.png`):
  `(15,9), (16,8), (17,10), (19,10), (14,6), (10,3), (13,5), (5,4), (7,4), (3,8), (15,3)`.
- **Large snow restricted zones**: The `redCircledArea` ranges inside `MapEditor.generateEnemyPath()` fill multiple rectangles with snow tiles (`images/snow.png`). These positions enter the `invalidTiles` set, blocking tower placement and enemy path generation. Examples include `x:12–17, y:5–12` and `x:25–31, y:18–22`, which can be inspected through the `addSnow` routine.

## Enemy Path and Waves
- **Route layout**: The fixed path starts at `(0,10)`, follows a right→up→right→down→right→up→right zig-zag, and ends at `(28,6)`. Key turns such as `(5,10)`, `(12,6)`, `(25,12)`, and `(28,6)` receive `path_keypoint.png` tiles for visual reference.
- **Waypoint output**: Every key point produces an entity stored in `waypointList`, which `DroneEnemyFactory`, `GruntEnemyFactory`, `TankEnemyFactory`, `BossEnemyFactory`, and `DividerEnemyFactory` consume for movement logic.
- **Wave spawning**: `startEnemyWave()` composes a queue based on `NUM_DRONES`, `NUM_GRUNTS`, `NUM_TANKS`, `NUM_DIVIDERS`, and `NUM_BOSSES`, spawning each enemy at `(0,10)` with the configured `spawnDelay` interval.

## Placement, Interaction, and Restrictions
- `MapEditor.getInvalidTiles()` merges paths, obstacles, and snow zones into a single blacklist that `SimplePlacementController` and `HeroPlacementComponent` use to validate placement tiles.
- `MapHighlighter` collaborates with `TowerFactory` to preview legal placement tiles and highlight invalid regions in real time.
- `HeroPlacementComponent` checks candidate cells with the `MapEditor` and calls `spawnHeroAt`, which in turn reads hero configurations from `configs/hero*.json`.

## Asset Dependencies
- Terrain base: `images/mmap.png`
- Path texture: `images/path.png`
- Path key points: `images/path_keypoint.png`
- Snow texture: `images/snow.png`
- Obstacles: `images/crystal.png` (crystal), `images/snowtree.png` (snow tree)
- Audio: `sounds/BGM_03_mp3.mp3` as background music, `sounds/homebase_hit_sound.mp3` as the event sound effect

# UML Diagram
<img width="831" height="551" alt="image" src="https://github.com/user-attachments/assets/e2dbce53-6d55-43a1-aa50-8037768187f2" />
