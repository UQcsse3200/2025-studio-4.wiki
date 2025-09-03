## Advanced Features

### Biome Generation 🏜️❄️

**Automatic Terrain Diversification:**
- **Desert Blocks**: 3 random 5×5 areas
- **Snow Blocks**: 2 random 7×7 areas
- **Smart Placement**: Avoids overwriting paths and placement areas

### Collision Detection

**Occupied Tile Tracking:**
- Maintains `Set<String>` of occupied coordinates
- Prevents multiple entities per tile
- Supports dynamic updates during gameplay

### Pathfinding Integration

**Enemy Navigation Support:**
- Fixed path coordinates for predictable AI behavior
- Key waypoints for navigation algorithm optimization
- Clear visual markers for debugging and gameplay