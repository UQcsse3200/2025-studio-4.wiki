# Overview
The **Home (Main Menu)** is the game’s entry screen. Players can start/continue the game, open **Settings**, or quit. The screen uses the project skin and a full-screen background image.

## UI
- Full-screen background: `images/main_menu_background.png`
- Buttons:
  - **Play / Continue**
  - **Settings**
  - **Quit**
- All elements are Scene2D widgets styled via the project skin.

## Behavior
- Opening **Settings** from Home shows the settings in **non-overlay** mode (no dim background; the menu background remains visible).

## Architecture
- Scene2D **Stage + Skin** for layout
- **ResourceService** preloads textures used by the main menu
- The Settings screen reuses the in-game component, but constructed in **non-overlay** mode:
  - `new SettingsMenuDisplay(game)`

## Integration
```java
// In your main menu screen setup:
ui.addComponent(new SettingsMenuDisplay(game)); // non-overlay (page-style)
```

## Troubleshooting

“Asset not loaded: images/main_menu_background.png”
Ensure the texture is preloaded for the main menu screen. The settings component avoids loading this asset when used as an in-game overlay.
