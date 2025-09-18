# Map Selection

A lightweight screen shown after “New Game” that lets players choose a map. Reuses the main menu background, supports prev/next navigation, and falls back to a default placeholder so players aren’t soft-locked.

## Files (New)

screens/MapSelectionScreen.java — builds the screen, preloads background, registers UI.

components/mainmenu/MapSelectionDisplay.java — renders title, thumbnail, and buttons; discovers maps.

components/mainmenu/MapSelectionActions.java — handles Play / Back (and optional Prev/Next) events.

## Player Flow

Main Menu → New Game

Map Selection

Title: Select Map

Large thumbnail (fallback if needed)

Name: Map 1 (Default) when no maps exist

Back (bottom-left) • Play (bottom-right) • Prev/Next when >1 map

Play → MAIN_GAME with selected mapId (or null for default)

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