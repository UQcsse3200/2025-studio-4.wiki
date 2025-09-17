The terrain in the provided example game uses tiles, placed orthogonally. The game includes functionality for creating terrains in different orientations, and converting from tile positions to world-space positions.

## Key Components
- `TerrainComponent`: This component, when attached to an entity, can be used to create and render a terrain. This is generally done through the `TerrainFactory` rather than directly instantiating it.
- `TerrainFactory`: Where terrains get created, by choosing the orientation and filling in the tiles. When creating the factory, the desired tile orientation can be chosen. The `TerrainFactory` can then be used to create all the terrains in your game.
- `TerrainTile`: Represents a single tile in the terrain. This can be modified to add features like walking speed, particle effects, and sound effects.

## Map design
### Map texture
<img src="https://github.com/UQcsse3200/2025-studio-4/blob/6ff2de6b827cd80a2fb536cd59dc6374226cbc82/source/core/assets/images/mmap.png" width="500"/>

### Grid Specification

Type: Orthographic (tile-based)

Size: 32 columns × 32 rows (total 1024 tiles)

Tile size: TILE_SIZE pixels (e.g., 32 or 64)
- World width: 32 * TILE_SIZE
- World height: 32 * TILE_SIZE

### Coordinate System

Origin at the bottom-left tile.
A tile’s integer coordinate is (x, y) where:

- x ∈ [0, 31] (left → right)
- y ∈ [0, 31] (bottom → top)

The world-space position of a tile is:
- worldX = x * TILE_SIZE
- worldY = y * TILE_SIZE

If your engine uses top-left origin for images, convert accordingly or flip the Y when mapping to tiles.

### Texture Placement

- Texture: map.png (the background/whole-map image)
- Anchor: place the bottom-left of the texture at tile (0,0) (world (0,0)).
- Coverage goal: texture should cover the entire 30×30 grid after uniform scaling.
