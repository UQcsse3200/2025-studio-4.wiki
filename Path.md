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

### 3. Placeable Areas Generation 🎯

The system automatically generates tower placement zones around the enemy path.

**Mechanics:**
- **Range**: 2-tile radius around all path tiles
- **Visual Indicator**: White semi-transparent tiles with borders
- **Smart Placement**: Avoids overlapping with path tiles
- **Dynamic Generation**: Updates automatically when path changes

**Placement Rules:**
- Towers can only be placed within designated placeable areas
- Areas are clearly marked for player guidance
- Prevents towers from blocking enemy movement

### 4. Crystal Spawning System 💎

Strategic objectives are automatically placed at key locations.

**Features:**
- **Default Location**: End of enemy path (29, 6)
- **Collision Prevention**: Tracks occupied tiles to prevent overlap
- **Flexible Positioning**: Supports custom crystal placement
- **Visual Feedback**: Uses crystal textures for clear identification

### 5. Interactive Tower Building 🏗️

Real-time tower placement system with intuitive controls.

**Controls:**
- **Q Key**: Place tower above player position
- **Smart Validation**: Only allows placement in valid areas
- **Visual Feedback**: Immediate placement confirmation

**Placement Logic:**
```java
// Validation checks:
1. Player position → Convert to tile coordinates
2. Check if target tile is in placeable area
3. Verify no existing path or tower conflicts
4. Place tower and update occupied tiles tracking
```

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

2. **Custom Crystal Placement:**
   ```java
   editor.spawnCrystal(new GridPoint2(x, y));
   ```

3. **Cleanup:**
   ```java
   editor.cleanup(); // Call in dispose() method
   ```

### For Players

1. **Tower Placement:**
   - Move player character to desired location
   - Press **Q** to place tower above player
   - Only works in white highlighted areas

2. **Visual Cues:**
   - **Brown Path**: Enemy movement route
   - **White Areas**: Valid tower placement zones
   - **Highlighted Points**: Strategic waypoints
   - **Crystal**: Objective to defend

## Configuration Options

### Customizable Parameters

```java
private int placeableRange = 2;        // Tower placement radius
private static final GridPoint2 PLAYER_SPAWN = new GridPoint2(10, 10);
private static final int NUM_TREES = 7;       // Environment decoration
private static final float WALL_WIDTH = 0.1f; // Boundary walls
```

### Asset Paths
```java
"images/path.png"           // Enemy path texture
"images/path_keypoint.png"  // Waypoint markers
"images/crystal.png"        // Objective crystal
"images/tree.png"           // Tower/obstacle texture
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