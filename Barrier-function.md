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
<img width="326" height="311" alt="image" src="https://github.com/user-attachments/assets/54500107-61ed-4760-aff9-09bac2a03995" />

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
# UML Diagram
<img width="1000" height="662" alt="image" src="https://github.com/user-attachments/assets/2315b0e5-29f8-4021-8aa9-5a469eb09a27" />
<img width="1000" height="601" alt="屏幕截图 2025-09-18 010335" src="https://github.com/user-attachments/assets/90e6e54d-a63d-4df4-8961-80516a3f83bc" />

