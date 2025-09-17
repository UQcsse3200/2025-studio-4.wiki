# Map Path System Wiki

## Overview

The Map Path system is a core component of the tower defense game that provides dynamic map editing capabilities during runtime. It allows for automated enemy path generation, strategic placement areas, and interactive tower placement mechanics.

## Core Components

### ForestGameArea
The main game area class that initializes the map editor and manages the overall game environment.

### MapEditor
The primary class responsible for runtime map editing functionality, including path generation, placement area management, and interactive tower building.

## Key Features

### 1. Automated Enemy Path Generation 🛤️

The system generates a predefined fixed path for enemies to follow through the map.

**How it works:**
- Creates a strategic S-shaped path from left to right across the map
- Path coordinates are hardcoded for consistent gameplay experience
- Path tiles use `path.png` texture for visual representation

**Path Coordinates:**
```java
        int[][] fixedPath = {
                // Start from the left
                {0, 10}, {1, 10}, {2, 10}, {3, 10}, {4, 10},

                // First turn up
                {5, 10}, {5, 9}, {5, 8}, {5, 7}, {5, 6},

                // Walk to the right first segment
                {6, 6}, {7, 6}, {8, 6}, {9, 6}, {10, 6}, {11, 6},

                // Turn down
                {12, 6}, {12, 7}, {12, 8}, {12, 9}, {12, 10}, {12, 11}, {12, 12},

                // Walk to the right for a longer distance
                {13, 12}, {14, 12}, {15, 12}, {16, 12}, {17, 12}, {18, 12},
                {19, 12}, {20, 12}, {21, 12}, {22, 12}, {23, 12}, {24, 12},

                // Turn up
                {25, 12}, {25, 11}, {25, 10}, {25, 9}, {25, 8}, {25, 7}, {25, 6},

                // Finally walk to the right for 4 coordinates
                {26, 6}, {27, 6}, {28, 6}, {29, 6}
        };
```

### 2. Key Path Points Definition 📍

Strategic waypoints are automatically marked along the enemy path for navigation and gameplay mechanics.

**Key Waypoints:**
- **Start Point**: (0, 10) - Enemy spawn location
- **First Turn**: (5, 10) - Initial direction change
- **Vertical Segment End**: (5, 6) - Upward movement completion
- **Horizontal Segment End**: (12, 6) - Rightward movement completion
- **Descent End**: (12, 12) - Downward movement completion
- **Long Stretch End**: (25, 12) - Extended horizontal movement completion
- **Final Ascent**: (25, 6) - Last upward movement completion
- **End Point**: (29, 6) - Enemy destination/crystal location

**Visual Representation:**
- Key points are marked with `path_keypoint.png` texture
- Provides clear visual feedback for strategic planning


### 4. Home base Spawning System 

Strategic objectives are automatically placed at key locations.

**Features:**
- **Default Location**: End of enemy path (31, 6)
- **Collision Prevention**: Tracks occupied tiles to prevent overlap
- **Visual Feedback**: Obvious attack effect,Obvious sound effects of being attacked

## Technical Implementation

### Tile Management System

**Layer Structure:**
- **Base Layer** (Index 0): Grass terrain foundation
- **Path Layer** (Dynamic): Enemy movement routes
- **Overlay Layer**: Biomes, rivers, and special terrain

**Texture Filtering:**
```java
texture.setFilter(Texture.TextureFilter.Nearest, Texture.TextureFilter.Nearest);
```
Ensures crisp pixel-perfect rendering without blur artifacts.

### Memory Management

**Asset Loading:**
- Textures: `forestTextures[]` array
- Atlases: `forestTextureAtlases[]` array  

**Cleanup Process:**
```java
public void cleanup() {
    // Dispose all placed towers
    // Clear tile tracking maps
    // Reset occupied tile sets
    // Clean waypoint lists
}
```

### Input System Integration

**Multi-Input Support:**
```java
InputMultiplexer multiplexer = new InputMultiplexer();
multiplexer.addProcessor(mapEditor);
multiplexer.addProcessor(originalProcessor);
```

Ensures map editing doesn't interfere with existing game controls.

## Usage Guidelines

### For Developers

1. **Initialization:**
   ```java
   MapEditor editor = new MapEditor(terrain, player);
   editor.enableEditor();
   editor.generateEnemyPath();
   ```

2. **Cleanup:**
   ```java
   editor.cleanup(); // Call in dispose() method
   ```

## Configuration Options

### Customizable Parameters

```java
private static final GridPoint2 PLAYER_SPAWN = new GridPoint2(31, 6);
private static final float WALL_WIDTH = 0.1f; // Boundary walls
```

### Asset Paths
```java
"images/path.png"           // Enemy path texture
"images/path_keypoint.png"  // Waypoint markers
"images/basement.png"        // Objective homeBase
```


### Planned Features
- Dynamic path generation algorithms
- Multiple difficulty path configurations
- Advanced biome interaction systems
- Tower upgrade mechanics integration
- Multiplayer synchronized editing

### Extension Points
- Custom tile type registration
- Pluggable pathfinding algorithms
- Configurable placement validation rules
- Dynamic terrain modification system
classDiagram
    direction LR

    class ForestGameArea {
      +create() void
      -spawnTerrain() void
      -spawnPlayer() Entity
      -registerBarrierAndSpawn(int[][]) void
      -registerSnowTreeAndSpawn(int[][]) void
      -mapEditor: MapEditor
      -terrainFactory: TerrainFactory
      -terrain: TerrainComponent
    }

    class MapEditor {
      +MapEditor(terrain: TerrainComponent, player: Entity)
      +generateEnemyPath() void
      -createPathTile(tx:int, ty:int) void
      -getOrCreatePathLayer(base:TiledMapTileLayer) TiledMapTileLayer
      -markKeypoint(pos: GridPoint2) void
      +addSnow(x:int, y:int) void
      +getInvalidTiles() Map~String,GridPoint2~
      +registerBarrierCoords(int[][]) void
      +registerSnowTreeCoords(int[][]) void
      -initializePathTile() void
      -initializeKeypointTile() void
      -initializeSnowTile() void
      -pathTiles: Map~String,GridPoint2~
      -keyWaypoints: List~GridPoint2~
      -snowCoords: List~GridPoint2~
      -invalidTiles: Map~String,GridPoint2~
      -barrierTiles: Map~String,GridPoint2~
      -snowTreeTiles: Map~String,GridPoint2~
      -pathTile: TiledMapTile
      -keypointTile: TiledMapTile
      -snowTile: TiledMapTile
      -terrain: TerrainComponent
    }

    class TerrainFactory {
      +createTerrain(type: TerrainType) TerrainComponent
    }

    class TerrainComponent {
      +getMap() TiledMap
      +getMapBounds(layerIdx:int) GridPoint2
      +getTileSize() float
    }

    class TiledMap {
      +getLayers() MapLayers
    }

    class MapLayers {
      +get(idx:int) MapLayer
      +getCount() int
      +add(layer: MapLayer) void
    }

    class TiledMapTileLayer {
      +getWidth() int
      +getHeight() int
      +getTileWidth() int
      +getTileHeight() int
      +getCell(x:int,y:int) Cell
      +setCell(x:int,y:int,cell:Cell) void
      +setName(name:String) void
      -name: String
    }

    class StaticTiledMapTile {
      +StaticTiledMapTile(region: TextureRegion)
    }

    class ServiceLocator {
      +getResourceService() ResourceService
    }

    class ResourceService {
      +getAsset(path:String, klass:Class) <T>
    }

    ForestGameArea --> TerrainFactory : uses
    ForestGameArea --> TerrainComponent : creates & holds
    ForestGameArea --> MapEditor : creates & calls
    MapEditor --> TerrainComponent : reads layers/map
    TerrainComponent --> TiledMap : owns
    TiledMap --> MapLayers : owns
    MapLayers --> TiledMapTileLayer : contains
    MapEditor --> TiledMapTileLayer : create/use "path-layer"
    MapEditor --> StaticTiledMapTile : build path/keypoint/snow tiles
    MapEditor --> ServiceLocator : asset access
    ServiceLocator --> ResourceService : provides
