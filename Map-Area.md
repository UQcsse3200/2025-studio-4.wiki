# Map System Architecture

## Overview

This project uses a LibGDX TiledMap-based map system, managed by the `TerrainFactory` class. The map system employs orthogonal projection rendering and supports dynamic map generation with layer management.

## Map Generation Process

### 1. Basic Map Configuration

#### Core Parameters
```java
// Base grid size definition
private static final GridPoint2 MAP_SIZE = new GridPoint2(32, 32);

// Tile world unit size
private TerrainComponent createForestDemoTerrain(float tileWorldSize) {
    return createForestDemoTerrain(0.5f); // Each tile is 0.5 world units
}
```

#### Map Dimensions
- **Grid Size**: 32 × 32 tiles
- **Map Type**: Currently supports `FOREST_DEMO` type
- **Rendering Orientation**: Orthogonal projection
- **Tile World Size**: 0.5 world units per tile

### 2. Map Creation Workflow

#### Step 1: Terrain Factory Initialization
```java
TerrainFactory factory = new TerrainFactory(cameraComponent, TerrainOrientation.ORTHOGONAL);
```

#### Step 2: Texture Loading and Size Calculation
```java
// Load the main map texture
Texture mmapTex = ServiceLocator.getResourceService().getAsset("images/mmap.png", Texture.class);

// Calculate pixel size per tile based on texture dimensions
int tilePixelW = Math.max(1, Math.round((float) mmapTex.getWidth() / MAP_SIZE.x));
int tilePixelH = Math.max(1, Math.round((float) mmapTex.getHeight() / MAP_SIZE.y));
GridPoint2 tilePixelSize = new GridPoint2(tilePixelW, tilePixelH);
```

**Calculation Logic**:
1. Load `mmap.png` texture and get its actual pixel dimensions
2. Divide texture dimensions by 32×32 grid to get pixel size per tile
3. Ensure minimum 1 pixel per tile using `Math.max(1, ...)`

#### Step 3: Layer Creation
The map consists of two main layers:

**Dummy Tile Layer**:
```java
TiledMapTileLayer dummyLayer = new TiledMapTileLayer(MAP_SIZE.x, MAP_SIZE.y, tileSize.x, tileSize.y);
tiledMap.getLayers().add(dummyLayer);
```
- **Size**: 32 × 32 tiles
- **Purpose**: Provides base grid structure
- **Type**: `TiledMapTileLayer`

**Image Layer (mmap)**:
```java
mmapTex.setFilter(Texture.TextureFilter.Nearest, Texture.TextureFilter.Nearest);
TiledMapImageLayer mmapLayer = new TiledMapImageLayer(new TextureRegion(mmapTex), 0, 0);
mmapLayer.setName("mmap");
tiledMap.getLayers().add(mmapLayer);
```
- **Content**: `mmap.png` texture
- **Position**: (0, 0) coordinates
- **Purpose**: Actual displayed map background
- **Type**: `TiledMapImageLayer`

#### Step 4: Renderer Configuration
```java
TiledMapRenderer renderer = createRenderer(tiledMap, tileWorldSize / tilePixelSize.x);
```

**Renderer Details**:
- **Type**: `OrthogonalTiledMapRenderer`
- **Scale**: Calculated based on world unit to pixel unit ratio
- **Orientation**: Orthogonal projection
<img width="512" height="512" alt="mmap" src="https://github.com/user-attachments/assets/0e48eb58-e39b-4b2b-9efb-fa45029bfb46" />

### 3. Coordinate System

#### World Position Conversion
```java
public Vector2 tileToWorldPosition(int x, int y) {
    switch (orientation) {
        case ORTHOGONAL:
            return new Vector2(x * tileSize, y * tileSize);
        // ... other projection methods
    }
}
```

**Coordinate Ranges**:
- **Map Coordinates**: (0,0) to (31,31)
- **World Units**: (0,0) to (15.5, 15.5) [32 tiles × 0.5 units/tile]
<img width="512" height="512" alt="image" src="https://github.com/user-attachments/assets/9680e500-d8b3-4154-920a-61c31d38c4fd" />


## Technical Implementation Details

### Texture Filtering
```java
mmapTex.setFilter(Texture.TextureFilter.Nearest, Texture.TextureFilter.Nearest);
```
Uses nearest neighbor filtering to ensure pixel art clarity.

### World Unit Conversion
- **Tile World Size**: 0.5f units
- **Scale Calculation**: `tileWorldSize / tilePixelSize.x`
- **Coordinate System**: Orthogonal grid-based positioning

## Extensibility Design

### Terrain Type Enumeration
```java
public enum TerrainType {
    FOREST_DEMO  // Currently supported terrain type
}
```

### Factory Pattern Benefits
- Support for multiple terrain type extensions
- Unified creation interface
- Flexible renderer configuration

# UML Diagram
<img width="992" height="912" alt="image" src="https://github.com/user-attachments/assets/288265e5-d4ed-4a3d-80ab-670fdcc4f582" />
