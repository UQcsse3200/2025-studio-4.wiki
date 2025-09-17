## Save & Load System

The **Save & Load System** is a comprehensive game state persistence mechanism that allows players to save their progress and resume gameplay at any point. It handles player data, game state, and provides a user-friendly interface for managing multiple save files.

### System Architecture & Components

* **SaveGameService:** Core service managing save/load operations with JSON serialization.
* **SaveSelectionScreen:** UI interface for browsing, loading, and managing save files.
* **GameSaveData:** Data structure containing player position, health, gold, and timestamp.
* **Multiple Save Support:** Allows custom save file names and multiple save slots.

**Save Data Structure**
* **Player Position:** Vector2 coordinates (x, y) for player location in game world.
* **Player Health:** Integer value representing current health points.
* **Player Gold:** Integer value representing currency/score.
*  **Timestamp:** Long value for save file creation/modification time.
* **JSON Format:** Human-readable and easily debuggable save file format.

### File Management
* Save Directory: saves/ folder for all save files.
* **File Naming:** Custom names supported (e.g., "my_save.json", "backup.json").
* **Default Save:** game_save.json for quick save functionality.
* **Multiple Locations:** Searches local, internal, and build directories for compatibility.


**↓↓  Here’s a live demo  ↓↓**

https://github.com/user-attachments/assets/c7dba68b-a57d-4054-b36e-9ad6f5cdcafc

### Usage Guidelines

**For Developers**

1. Initialize SaveGameService in your game screen:

   ```java
   SaveGameService saveService = new SaveGameService(entityService);
   boolean success = saveService.saveGame("my_save");
   ```
2. Load game state with:
   ```java
   boolean loaded = saveService.loadGame("my_save");
   ```
3. Check for existing saves:
   ```java
   boolean hasSave = saveService.hasSaveFile();
   ```
4. Access save selection screen:
   ```java
   game.setScreen(GdxGame.ScreenType.SAVE_SELECTION);
   ```

**For Players**

* Use "Save Game" in pause menu to create quick saves.
* Access "Load Game" from main menu to browse all saves.
* Delete old saves to free up space.
* Load any save file to resume from that exact point.
* Save files show creation date for easy identification.

# UML Diagram
![Save   Load](https://github.com/user-attachments/assets/9fbe6d53-b949-44b2-acf5-7bdf1aa38813)
