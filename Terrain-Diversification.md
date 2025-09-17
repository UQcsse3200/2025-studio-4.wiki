## Advanced Features

### Biome Generation 

**Automatic Terrain Diversification:**

* **Snow Blocks**: 2 random 7×7 areas
* **Smart Placement**: Avoids overwriting paths and placement areas

### Collision Detection

**Occupied Tile Tracking:**

* Maintains `Set<String>` of occupied coordinates
* Prevents multiple entities per tile
* Supports dynamic updates during gameplay

### Pathfinding Integration

**Enemy Navigation Support:**

* Fixed path coordinates for predictable AI behavior
* Key waypoints for navigation algorithm optimization
* Clear visual markers for debugging and gameplay


### Snow Tile System

* Initialize snow textures with nearest filtering to prevent blurring during zoom
* Automatically match snow tile dimensions to base map layer for consistency
* Handle texture loading failures gracefully with error logging and null fallback
* Apply snow overlay to specified coordinate ranges for visual terrain variation
* Use StaticTiledMapTile with TextureRegion for efficient rendering performance

```java
private void initializeSnowTile() {
    try {
        Texture snowTexture = ServiceLocator.getResourceService().getAsset("images/snow.png", Texture.class);
        // Avoid blurring when zooming
        snowTexture.setFilter(Texture.TextureFilter.Nearest, Texture.TextureFilter.Nearest);

        // Make the snow tile size consistent with the base tile layer
        TiledMapTileLayer baseLayer = (TiledMapTileLayer) terrain.getMap().getLayers().get(0);
        int tileW = baseLayer.getTileWidth();
        int tileH = baseLayer.getTileHeight();
        int regionW = Math.min(tileW, snowTexture.getWidth());
        int regionH = Math.min(tileH, snowTexture.getHeight());
        TextureRegion region = new TextureRegion(snowTexture, 0, 0, regionW, regionH);
        snowTile = new StaticTiledMapTile(region);
        System.out.println("✅ snow.png tile initialized successfully");
    } catch (Exception e) {
        System.out.println("⚠️ snow.png tile initialization failed: " + e.getMessage());
        snowTile = null;
    }
}
```

### Barrier Generation

* Generate barriers at predefined coordinate arrays (BARRIER_COORDS)
* Support multiple obstacle types including barriers, snow trees, and crystal obstacles
* Block tower placement by registering coordinates as invalid tiles in MapEditor
* Cache barrier coordinates locally if MapEditor not yet initialized during spawn
* Styled with dark/negative assets for visual consistency across obstacle types

```java
// Predefined barrier coordinates
private static final int[][] BARRIER_COORDS = new int[][]{
    {27, 9}, {28, 9}, {29, 9}, {30, 9}, {31, 9},
    {26, 3}, {27, 3}, {28, 3}, {29, 3}, 
    {5, 24}, {8, 20},
    {8, 15}, {5, 17}, {11, 14}, {3, 18}, 
    {7, 25}, {2, 15}, {6, 29}, 
};

private void registerBarrierAndSpawn(int[][] coords) {
    if (coords == null) return;
    for (int[] p : coords) {
        if (p == null || p.length != 2) continue;
        spawnEntityAt(ObstacleFactory.createBarrier(), new GridPoint2(p[0], p[1]), true, false);
    }
    if (mapEditor != null) {
        mapEditor.registerBarrierCoords(coords);
    }
}
```

### Invalid Terrain Management System

* **Unified Invalid Tile Tracking**: `getInvalidTiles()` consolidates all restricted areas into single map
* **Multi-source Restriction**: Combines pathTiles, barrierTiles, snowTreeTiles, and snowCoords
* **Dynamic Updates**: Clears and rebuilds invalid tiles map on each call for real-time accuracy  
* **String-based Indexing**: Uses "x,y" coordinate format for efficient HashMap lookups
* **Comprehensive Coverage**: Ensures no tower placement conflicts across all terrain types

```java
public Map<String, GridPoint2> getInvalidTiles() {
    invalidTiles.clear();
    invalidTiles.putAll(pathTiles);
    invalidTiles.putAll(barrierTiles);
    invalidTiles.putAll(snowTreeTiles);
    snowCoords.forEach(coord -> invalidTiles.put(coord.x + "," + coord.y, coord));
    return invalidTiles;
}
```

### Invalid Terrain Areas

* Define restricted zones using coordinate ranges (redCircledArea arrays)
* Prevent tower placement through unified invalid tile tracking system
* Apply snow overlay to visually distinguish blocked areas from buildable terrain
* Show red overlay when hovering over blocked tiles for clear player feedback
* Support both individual coordinates and area ranges for flexible restriction definition

```java
int[][] redCircledArea = {
    {12, 17, 5, 12}, 
    {9, 17, 3, 5}, 
    {21, 23, 10, 19},
    {24, 26, 16, 19},
    {25, 31, 18, 20},
    {27, 31, 21, 22},
    {18, 24, 9, 12},
    {18, 22, 6, 9},
    {0, 21, 0, 3},
    {0, 4, 4, 9},
    {22, 24, 0, 2},
    {25, 31, 0, 1},
    {30, 31, 2, 5},
    {30, 31, 6, 7},
};

for (int[] range : redCircledArea) {
    int startX = range[0];
    int endX = range[1];
    int startY = range[2];
    int endY = range[3];
    
    System.out.println("🔴InvalidTiles: x=" + startX + "-" + endX + ", y=" + startY + "-" + endY);
    
    for (int x = startX; x <= endX; x++) {
        for (int y = startY; y <= endY; y++) {
            addSnow(x, y);
        }
    }
}
```

### Snow Tree Management

* Generate snow tree obstacles at specified SNOWTREE_COORDS locations
* Register snow tree positions as invalid tiles to prevent tower placement
* Store coordinates in HashMap using "x,y" string keys for efficient lookup
* Spawn snow tree entities with obstacle collision properties enabled
* Avoid placement on existing path coordinates to maintain route accessibility

```java
// Predefined snow tree coordinates - avoiding path coordinates
private static final int[][] SNOWTREE_COORDS = new int[][]{
    {15, 9}, {16, 8}, {17, 10}, {19, 10}, {14, 6}, 
    {10, 3}, {13, 5}, {5, 4}, {7, 4}, {3, 8}, {15, 3}
};

private void registerSnowTreeAndSpawn(int[][] coords) {
    if (coords == null) return;
    for (int[] p : coords) {
        if (p == null || p.length != 2) continue;
        spawnEntityAt(ObstacleFactory.createSnowTree(), new GridPoint2(p[0], p[1]), true, false);
    }
    if (mapEditor != null) {
        mapEditor.registerSnowTreeCoords(coords);
    }
}

public void registerSnowTreeCoords(int[][] coords) {
    if (coords == null) return;
    for (int[] p : coords) {
        if (p == null || p.length != 2) continue;
        String key = p[0] + "," + p[1];
        snowTreeTiles.put(key, new GridPoint2(p[0], p[1]));
    }
}
```

### Coordinate Registration System

* **Deferred Registration**: Handle MapEditor unavailability during early initialization
* **Multi-format Support**: Process coordinate arrays with null-safety and validation
* **Real-time Integration**: Dynamic addition to invalidTiles map via getInvalidTiles()
* **Collision Prevention**: Ensure towers cannot be placed on any registered invalid coordinates
* **Visual Feedback**: Integration with UI overlay system for blocked tile indicators

```java
// Key waypoint marking for visual feedback
for (GridPoint2 wp : keyWaypoints) {
    markKeypoint(wp);
}

// Unified registration pattern used across all coordinate types
private void registerCoordinates(int[][] coords, String coordinateType) {
    if (coords == null) return;
    for (int[] p : coords) {
        if (p == null || p.length != 2) continue;
        // Process coordinates based on type
        // Register to appropriate tile map (barrierTiles, snowTreeTiles, etc.)
        // Spawn corresponding entities if needed
    }
}
```