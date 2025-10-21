## Game Victory Cutscene

The **Game Over Cutscene**  is a dramatic narrative sequence that triggers when players fail to defend their base. It features a cinematic Boss appearance with dialogue to enhance the defeat experience and provide player feedback in an immersive story-driven format.
### System Architecture & Components

* **GameOverCutsceneScreen:** Main screen controller managing the defeat sequence.
* **GenericCutsceneScreen:** Base class providing common cutscene functionality.
* **Animation System:** Sequential stage-based animation controller with fade effects.
* **Dialog System:** Typewriter-effect text renderer with configurable speed.
* **Resource Management:** Texture and asset loading/disposal system.

**Cutscene Stages**
* **Stage 1:** Black Screen (1s) - Full-screen fade to black for dramatic effect.
* **Stage 2:** Boss Appearance (1.5s) - Boss sprite fades in from left side (400×400px).
* **Stage 3:** Dialog Box (2.5s) - Semi-transparent dialog box appears beside Boss.
* **Stage 4:** Typewriter Text (3s+) - Boss dialogue appears character-by-character (0.05s per char).
* **Stage 5:** Button Display (Post-dialogue +2s) - Action buttons fade in after Boss speech completes.
* Skip Functionality: Double-click anywhere to skip directly to button menu.

### File Management
* **Main Screen:** com.csse3200.game.screens.GameOverCutsceneScreen.java
* **Base Class:** com.csse3200.game.screens.GenericCutsceneScreen.java
* **Boss Asset:** source/core/assets/images/boss_enemy.png
* **Background:** source/core/assets/images/Game_Over.png
* **Trigger Point:** MainGameActions.onGameOver() - Called when player health reaches zero.


**↓↓  Here’s a live demo  ↓↓**

https://github.com/user-attachments/assets/4bde79e2-8006-49cb-8168-6fc2f6b08ffa



### Usage Guidelines

**For Developers**

1. Initialize Game Over screen with map context:

   ```java
            game.setScreen(GdxGame.ScreenType.GAME_OVER_CUTSCENE, false, currentMapId);
   ```
2. Customize Boss dialogue:
   ```java
       private String getBossDialog(String mapId) {
       return "Your custom Boss dialogue here";
   }
   ```
3. Adjust animation timing:
   ```java
   private float blackScreenDuration = 1f;
   private float bossAppearDelay = 1.5f;
   private float dialogBoxDelay = 2.5f;
   private float textStartDelay = 3f;
   private float typingSpeed = 0.05f;  // seconds per character
   ```
4. Handle button actions:
   ```java
         restartBtn.addListener(new ChangeListener() {
       @Override
       public void changed(ChangeEvent event, Actor actor) {
           game.setScreen(GdxGame.ScreenType.MAIN_GAME, false, currentMapId);
       }
   });
   ```
5. Proper resource cleanup:
```java
      @Override
   public void dispose() {
       super.dispose();
       if (dialogFont != null) dialogFont.dispose();
       if (blackScreenTexture != null) blackScreenTexture.dispose();
       if (dialogBoxTexture != null) dialogBoxTexture.dispose();
   }
   ```

**For Players**

* **Automatic Trigger:** Cutscene plays automatically when base health reaches zero.
* **Interactive Skip:** Double-click anywhere to skip animation and view buttons immediately.

**Action Options:**
* **Restart: **Replay current map from beginning.
* **Main Menu:** Return to main menu (score saved automatically).
* **Immersive Experience:** Watch Boss taunt to understand story context.
* **Scoring: **Final score submitted to leaderboard before cutscene displays.
* **No Mid-Cutscene Pause:** Must complete or skip to interact with buttons.

# UML Diagram

  

<img width="1775" height="718" alt="GameOverCutscence" src="https://github.com/user-attachments/assets/d35598cc-ecfd-4150-86cb-7e908f72e296" />

