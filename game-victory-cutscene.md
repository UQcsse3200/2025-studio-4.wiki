## Game Victory Cutscene

The **Game Victory Cutscene**  is a multi-stage celebration sequence that rewards player success with scrolling victory text followed by a dramatic Boss threat, setting up future challenges while providing satisfying victory feedback.

### System Architecture & Components

* **VictoryScreen:** Main screen controller managing three-stage victory sequence.
* **Stage System:** Enum-based state machine (SCROLLING_TEXT → BOSS_DIALOG → VICTORY_DISPLAY).
* **Scroll Animation:** Smooth vertical text movement with center-pause mechanics.
* **Dialog System:** Character-by-character text reveal with configurable typing speed.
* **Score Integration:** Automatic leaderboard submission for victory achievements.

**Victory Sequence Stages**
* **Stage 1:** Victory Scroll (Dynamic) - Congratulatory text scrolls from bottom to center.
* Pauses 3 seconds at center for reading.
* Different text for first map vs. both maps completed.

* **Stage 2:** Boss Warning (Post-scroll) - Boss appears with threatening dialogue.
* Boss fades in from left (1s delay).
* Dialog box appears (2s delay).
* Typewriter dialogue begins (2.5s delay).
* "I will return..." threat message.

* **Stage 3:** Victory Menu (Post-Boss +2s) - Final victory screen with action buttons.
* Buttons: Main Menu, Next Map, Play Again, Exit Game.
* Skip System: Double-click skips to final menu at any stage.

### File Management
* **Main Screen:** com.csse3200.game.screens.VictoryScreen.java
* **Boss Asset:** source/core/assets/images/boss_enemy.png
* **Victory Background:** source/core/assets/images/Game_Victory.png
* ** Trigger Point:** MainGameActions.onVictory() - Called when all waves defeated.
* **Score Submission:** Automatic via GameSessionManager.submitScoreIfNotSubmitted(true).


**↓↓  Here’s a live demo  ↓↓**



### Usage Guidelines

**For Developers**

1. Trigger victory screen with map context:

   ```java
         game.setScreen(GdxGame.ScreenType.VICTORY, false, currentMapId);
   ```
2. Customize scroll text by map:
   ```java
      private void createScrollingText() {
       String scrollText = currentMapId == null ? 
           "First map victory text" : "Final victory text";
       // Configure label with scrollText
   }
   ```
3. Adjust animation parameters:
   ```java
   private float scrollSpeed = 50f;  // pixels per second
   private float typingSpeed = 0.05f;  // seconds per character
   private float bossAppearDelay = 1f;
   private float dialogBoxDelay = 2f;
   private float waitAfterTextDuration = 2f;
   ```
4. Handle Boss dialog stage:
   ```java
      private void createBossDialog() {
       dialogFont = new BitmapFont();
       dialogFont.getData().setScale(1.8f);
       // Create Boss sprite, dialog box, and label
   }
   ```
5. Clean up dynamic textures:
```java
   @Override
   public void dispose() {
       if (dialogBoxTexture != null) {
           dialogBoxTexture.dispose();
       }
       // Dispose other resources
   }
   ```

6. Next map transition:
```java
   nextMapButton.addListener(new ChangeListener() {
       public void changed(ChangeEvent event, Actor actor) {
           game.setScreen(GdxGame.ScreenType.LEVEL_TRANSITION_CUTSCENE, 
                         false, "MapTwo");
       }
   });
   ```

**For Players**

* **Automatic Trigger:** Plays when all enemy waves are defeated and base survives.
* **Three-Part Experience:**

1. Read victory summary (scrolls to center).
2. Watch Boss final threat (story continuation).
3. Choose next action from menu.

* **Skip Anytime:** Double-click to jump directly to button menu.
* **Action Options:**
* Main Menu: Return to main menu.
* Next Map: Progress to next level (first map only).
* Play Again: Replay current map.
* Exit Game: Close application.

* **Score Tracking:** Victory score automatically submitted to leaderboard.
* **Story Continuity:** Boss dialogue hints at future content/challenges.
* **Reward Feedback:** Extended celebration sequence acknowledges player achievement.

# UML Diagram


![GameVictoryCutscene](https://github.com/user-attachments/assets/33dec18b-4e21-42f6-a4b6-dec5dea1b40b)