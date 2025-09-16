

## Homebase

The **Homebase** is the central objective of the game and the primary structure that players must defend. Together with the Crystal, it defines the win/lose condition of the tower defense gameplay.

### Homebase Creation & Role

* Replaces the original `Player` entity with a **fixed Homebase**.
* Positioned at predetermined coordinates, cannot be moved.
* Acts as the **final defense point**: if its HP reaches **zero**, the game ends immediately.

### Enemy Targeting

* All enemy units automatically **set the Homebase as their navigation goal**.
* Enemy AI follows the predefined path and advances directly toward the Homebase.
* Prevents enemies from shortcutting or targeting other objects.

### Homebase Damage Feedback

* **Visual Feedback**: Flashing or color-shift effect on the Homebase sprite when hit; optional particles (e.g., sparks, cracks).
* **Audio Feedback**: Distinct hit sound plays on each damage event.
* **Gameplay Impact**: Provides instant awareness of incoming damage and reinforces urgency to defend.
