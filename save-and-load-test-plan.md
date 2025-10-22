## 1. Test Objectives

This test verifies that the save/load system correctly saves and restores player game data.
Ensure that all player attributes (e.g., health, gold, inventory, quest progress, and game state) remain consistent between saves and loads.
## 2. Test Scope

Test content includes:

Player attributes (health, gold, level, experience points)

Game world state (current level, enemies, quests)

Inventory and equipment

File creation and error handling
## 3.Test Scenarios: Save & Load Functionality

Scenario 1: Basic Save and Load

Steps:

Start the game and enter level 3.

Set the player's health to 75 and gold to 230.

Save the game.

Reload the saved file.

Verify:

The player's health, gold, and level remain the same as before the save.

The inventory and quest progress are preserved.

No data is lost or corrupted.

Scenario 2: Save after a State Change

Steps:

The initial gold is 230.

Defeat an enemy, and the gold increases to 280.

Save the game.

Reload the saved file.

Verify:

Gold is correctly updated to 280.

Other attributes (health, level, items) remain unchanged.

The save system correctly reflects the state change.

Scenario 3: Save, Exit, and Reload

Steps:

Set HP to 60 and Level to 2.

Save the game.

Completely exit the application.

Restart and load a previous save.

Verification:

After reloading, HP = 60, Level = 2.

The game state is consistent across sessions.

No data is lost after a complete application restart.

Scenario 4: Multiple Save Slots

Steps:

Save to Slot 1 (HP = 100).

Change HP to 50.

Save to Slot 2.

Load each slot separately.

Verification:

Load Slot 1 with HP = 100.

Load Slot 2 with HP = 50.

Save slots operate independently and do not interfere with each other.

Scenario 5: Corrupted or Missing Save File

Steps:

Manually delete or modify the save file.

Try to load the deleted/corrupted file.

Verification:

The system displays an error message (e.g., "Save file is missing or corrupted").

The game does not crash or load invalid data.

The user safely returns to the main menu.

<img width="748" height="474" alt="截屏2025-10-22 19 51 34" src="https://github.com/user-attachments/assets/ff260044-abcb-4bf2-a164-9500d9d76c5c" />
















<img width="1054" height="542" alt="截屏2025-10-22 19 51 45" src="https://github.com/user-attachments/assets/0e7b2a5a-7672-41af-bb5d-be9e3092c811" />












## 4.Test results
This test verified the accuracy of the save and load functions. The character's health and gold were consistent before and after saving, and the game state was consistent before and after saving.
