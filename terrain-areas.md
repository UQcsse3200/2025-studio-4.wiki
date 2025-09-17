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
<img width="738" height="733" alt="image" src="https://github.com/user-attachments/assets/e520d4dd-d133-4c6b-a673-d55f97523fa5" />

# UML Diagram
<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/9f71c8ba-0f5f-4919-ba6c-4b990b24b04b" />
<img width="1000" height="631" alt="屏幕截图 2025-09-18 011113" src="https://github.com/user-attachments/assets/c889664a-83fe-4f55-9b38-fb6f796a9163" />
