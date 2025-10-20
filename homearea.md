## Homebase

The **Homebase** is the central objective of the game and the primary structure that players must defend. Together with the Crystal, it defines the win/lose condition of the tower defense gameplay.

### Homebase Creation & Role

* Replaces the original `Player` entity with a **fixed Homebase**.
* Positioned at predetermined coordinates, cannot be moved.
* Acts as the **final defense point**: if its HP reaches **zero**, the game ends immediately.
* **Homebase uses basement.png**
<img width="500" height="500" alt="homebase1" src="https://github.com/user-attachments/assets/499b2357-50bc-4bae-895f-9e7366de8d1d" />
<img width="500" height="500" alt="homebase2" src="https://github.com/user-attachments/assets/1e70f883-bae9-45c0-9301-918432380812" />


### Enemy Targeting

* All enemy units automatically **set the Homebase as their navigation goal**.
* Enemy AI follows the predefined path and advances directly toward the Homebase.
* Prevents enemies from shortcutting or targeting other objects.

### Homebase Damage Feedback

* **Visual Feedback**: Flashing or color-shift effect on the Homebase sprite when hit; optional particles (e.g., sparks, cracks).
* **Audio Feedback**: Distinct hit sound plays on each damage event.
* **Gameplay Impact**: Provides instant awareness of incoming damage and reinforces urgency to defend.

**↓↓  Here’s a live demo  ↓↓**

![freecompress-GdxGame-2025-09-17-17-43-50_1](https://github.com/user-attachments/assets/4097a5d3-821e-4d79-994e-103b7e88786c)

### Usage Guidelines

**For Developers**

1. Initialize Homebase in `ForestGameArea.create()` or manually spawn with:

   ```java
   Entity homebase = HomebaseFactory.create();
   spawnEntityAt(homebase, new GridPoint2(29, 6), true, true);
   ```
2. Preload `homebase_hit_sound.mp3` in the `ResourceService` to enable hit sound effects.
3. Bind Homebase HP to the game loop: if HP ≤ 0 → trigger Game Over UI.
4. Clean up in `dispose()` with `mapEditor.cleanup()` and asset unloading.

**For Players**

* Defend the Homebase at all costs — it is the enemy’s final target.
* Losing all Homebase HP ends the game immediately.
* Visual flashing + damage sound warn you when the Homebase is under attack.

# UML Diagram
<img width="1000" height="762.35" alt="image" src="https://github.com/user-attachments/assets/2afd0262-925b-406b-a7d4-e5e488c09f75" />
