## Scaling and Alignment System

### 1. Camera Positioning

#### Initial Camera Setup
```java
// Camera initial position
private static final Vector2 CAMERA_POSITION = new Vector2(7.5f, 7.5f);

// Default zoom level
private static final float DEFAULT_ZOOM = 1.4f;
```

#### Camera Configuration Process
1. **Position Setting**: Camera positioned at (7.5, 7.5) - the center of the 32×32 map
2. **Zoom Application**: 1.4x zoom factor applied for optimal viewing
3. **Alignment**: Ensures (0,0) aligns with screen bottom and (31,31) with screen top

### 2. Screen Alignment Mechanism

#### Alignment Parameters
- **Map Center**: (15.5, 15.5) in world units
- **Camera Position**: (7.5, 7.5) - offset from map center
- **Zoom Factor**: 1.4x magnification
- **Result**: Perfect screen alignment

#### Alignment Calculation
The alignment is achieved through a carefully designed parameter combination:

1. **Map Range**: 32×32 tiles = 16×16 world units
2. **Camera Offset**: (7.5, 7.5) from origin
3. **Zoom Effect**: 1.4x scaling factor
4. **Final Result**: 
   - Tile (0,0) → Screen bottom
   - Tile (31,31) → Screen top

### 3. Scaling Implementation

#### Zoom Configuration
```java
// Zoom constants
private static final float MIN_ZOOM = 0.5f;
private static final float MAX_ZOOM = 1.8f;
private static final float DEFAULT_ZOOM = 1.4f;

// Zoom application
public void setZoom(float zoom) {
    float clampedZoom = Math.max(MIN_ZOOM, Math.min(MAX_ZOOM, zoom));
    ((OrthographicCamera) camera).zoom = clampedZoom;
    camera.update();
}
```

#### Scaling Formula
```java
// Renderer scale calculation
float tileScale = tileWorldSize / tilePixelSize.x;
TiledMapRenderer renderer = new OrthogonalTiledMapRenderer(tiledMap, tileScale);
```