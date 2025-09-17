## Audio System

The **Audio System** is a comprehensive sound management framework that handles background music, sound effects, and user audio preferences. It provides volume controls, audio asset loading, and seamless integration with the game's settings system.

### Audio System Architecture & Components

* **ResourceService:** Core service for loading and managing audio assets (Music and Sound).
* **UserSettings:** Persistent storage for music and sound volume preferences.
* **SettingsMenuDisplay:** UI interface for real-time audio volume adjustment.
* **Multiple Audio Types:** Supports both Music (looping background) and Sound (short effects).

**Audio Asset Management**
* **Music Assets:** Background music with looping support and volume control.
* **Sound Effects:** Short audio clips for game actions (attacks, currency collection, etc.).
* **Asset Loading:** Automatic loading through ResourceService with fallback mechanisms.
* **Volume Control:** Separate sliders for music and sound effects (0-100%).

**Audio Features & Implementation**
* **Background Music:** Looping music with configurable volume and automatic playback.
* **Sound Effects:** Event-triggered sounds for player actions and game events.
* **Real-time Volume Control:** Live audio adjustment through settings menu.
* **Persistent Settings:** Audio preferences saved and restored between sessions.

### Available Audio Assets
**Background Music:**
* sounds/BGM_03_mp3.mp3 - Main game background music
* sounds/new_menutheme.mp3 - Menu theme music
**Sound Effects:**
* sounds/Impact4.ogg - Player attack sound
* sounds/homebase_hit_sound.mp3 - Homebase damage sound
* sounds/metal_scrap_currency_collect.ogg - Currency collection sound
* sounds/neurochip_currency_collect.ogg - Currency collection sound
* sounds/titanium_core_currency_collect.ogg - Currency collection sound

### Volume Control System
* **Music Volume:** Controls background music level (0-100%)
* **Sound Volume:** Controls sound effects level (0-100%)
* **Live Updates:** Volume changes apply immediately without restart
* **Persistent Storage:** Settings saved to user preferences file

### Usage Guidelines

**For Developers**

1. Load audio assets through ResourceService:
   ```java
   // Load music
   String[] musicFiles = {"sounds/BGM_03_mp3.mp3"};
   resourceService.loadMusic(musicFiles);
   
   // Load sound effects
   String[] soundFiles = {"sounds/Impact4.ogg", "sounds/homebase_hit_sound.mp3"};
   resourceService.loadSounds(soundFiles);
   ```
2. Play background music with volume control:
   ```java
   Music music = ServiceLocator.getResourceService().getAsset("sounds/BGM_03_mp3.mp3", Music.class);
   music.setLooping(true);
   music.setVolume(UserSettings.get().musicVolume);
   music.play();
   ```
3. Play sound effects:
   ```java
      Sound attackSound = ServiceLocator.getResourceService().getAsset("sounds/Impact4.ogg", Sound.class);
   attackSound.play();
   ```
4. Access settings screen for volume control:
  ```java
   game.setScreen(GdxGame.ScreenType.SETTINGS);
  ```

**For Players**

* Adjust Music Volume slider to control background music level.
* Adjust Sound Volume slider to control sound effects level.
* Changes apply immediately - no need to restart the game.
* Settings are automatically saved and restored next time you play.

# UML Diagram

![Audio System](https://github.com/user-attachments/assets/7e407b31-d60e-4ae6-a16d-5687a7e7a1e9)
