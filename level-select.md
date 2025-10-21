## Level Select

The **Level Select** is a difficulty management interface that allows players to customize their combat challenge level before entering battles. It provides three distinct difficulty tiers that scale enemy damage, offering both casual and hardcore gaming experiences.

### System Architecture & Components

* **Difficulty Enum:** Core difficulty system with three levels (EASY, MEDIUM, HARD).
* **DifficultyDisplay:** In-game HUD component showing current difficulty level.
* **MapSelectionActions:** Event handler applying difficulty settings to game areas.
* **Difficulty Multipliers:** Damage scaling system affecting enemy attack power.

**Difficulty Configuration**
* **EASY Mode:** 1× damage multiplier - Recommended for new players.
* **MEDIUM Mode:** 2× damage multiplier - Balanced challenge for experienced players.
* **HARD Mode:** 4× damage multiplier - Extreme challenge for veterans.
*  **Persistent Settings:** Selected difficulty applies throughout entire game session.
* **Visual Feedback: ** Current difficulty displayed in top-right corner during gameplay.

### File Management
* **Difficulty Class:** com.csse3200.game.utils.Difficulty.java
* **Display Component:** com.csse3200.game.components.maingame.DifficultyDisplay.java
* **Game Areas:** Applied to ForestGameArea.gameDifficulty and ForestGameArea2.gameDifficulty
* **Selection Logic:** Handled in MapSelectionActions.onMapSelected()


**↓↓  Here’s a live demo  ↓↓**

https://github.com/user-attachments/assets/923611a8-3b55-474e-b038-c70905be8fb6



### Usage Guidelines

**For Developers**

1. Define difficulty enum in your project:

   ```java
      public enum Difficulty {
       EASY(1),
       MEDIUM(2),
       HARD(4);
       
       private final int multiplier;
       
       public int getMultiplier() {
           return multiplier;
       }
   }
   ```
2. Apply difficulty to game areas:
   ```java
   ForestGameArea.gameDifficulty = difficulty;
   ForestGameArea2.gameDifficulty = difficulty;
   ```
3. Display difficulty in HUD:
   ```java
   entity.addComponent(new DifficultyDisplay());
   ```
4. Use multiplier in enemy damage calculation:
   ```java
   int finalDamage = baseDamage * gameDifficulty.getMultiplier();
   ```

**For Players**

* Select difficulty from map selection screen before starting game.
* Difficulty affects enemy damage output only.
* Enemy health and spawn rates remain constant across all difficulties.
* Higher difficulties test defensive strategy and positioning skills.
* Current difficulty displayed in top-right corner during gameplay.
* Difficulty cannot be changed mid-game - requires restart.

# UML Diagram

<img width="1116" height="719" alt="Level Selection" src="https://github.com/user-attachments/assets/39802d9e-ee9c-483d-bf91-fac74fe26405" />

