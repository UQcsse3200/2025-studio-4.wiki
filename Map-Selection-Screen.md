# Map Selection

A lightweight screen shown after “New Game” that lets players choose a map. Reuses the main menu background, supports prev/next navigation, and falls back to a default placeholder so players aren’t soft-locked.

## Files (New)

screens/MapSelectionScreen.java — builds the screen, preloads background, registers UI.

components/mainmenu/MapSelectionDisplay.java — renders title, thumbnail, and buttons; discovers maps.

components/mainmenu/MapSelectionActions.java — handles Play / Back (and optional Prev/Next) events.

## Player Flow (UML Diagrams)

UML Diagram

<img width="1528" height="868" alt="image" src="https://github.com/user-attachments/assets/10b7e01a-85a7-45e1-b948-e6ca02bbcce9" />

Sequence Diagram – New Game → Map Selection

<img width="1126" height="443" alt="image" src="https://github.com/user-attachments/assets/b396f25c-0bce-4a92-a843-d77cc3309818" />

Sequence Diagram – Back to Main Menu

<img width="711" height="297" alt="image" src="https://github.com/user-attachments/assets/999d563b-fa43-4f9d-aec5-108fbdd8088f" />

## Wiring

Enum: add MAP_SELECTION to GdxGame.ScreenType.

Screen factory:

``` java
case MAP_SELECTION: return new MapSelectionScreen(this);
```

Start game from selection:

```java
game.setScreen(GdxGame.ScreenType.MAIN_GAME, false, mapId); // mapId may be null
```

## Assets & Discovery

Maps auto-listed from assets/maps/*.tmx.

Optional thumbnails: images/maps/<mapId>.png (fallback used if missing).

Background: images/main_menu_background.png (preloaded in MapSelectionScreen.show()).

### UI/UX Notes

- Clean, panel-free layout; large centered thumbnail.

- Back and Play anchored to corners.

- Prev/Next arrows active only when multiple maps exist.

### Test (Headless-Safe)

- MapSelectionScreenSmokeTest: Verifies newScreen(MAP_SELECTION) returns MapSelectionScreen
- Visula Testing

### Future Work

- Load specific .tmx by mapId in MainGameScreen/area.

- Per-map metadata and real thumbnails.

- Keyboard/gamepad navigation.