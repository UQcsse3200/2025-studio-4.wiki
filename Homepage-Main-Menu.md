# overview
the **home (main menu)** is the game’s entry screen. players can start/continue, open **settings**, or quit. the main menu uses the project skin and a full-screen background image.

## ui
- full-screen background: `images/main_menu_background.png`
- buttons:
  - **play / continue**
  - **settings**
  - **quit**
- all elements are scene2d widgets using the project skin.

## behavior
- opening **settings** from home shows the settings screen in **non-overlay** mode (no dim; background remains visible).

## architecture
- **scene2d stage + skin** for layout.
- **resourceservice** preloads textures used by the main menu.
- **settings** reuses the same component as in-game but constructed in non-overlay mode:
  - `new SettingsMenuDisplay(game)`

## integration
```java
// in your main menu screen setup:
ui.addComponent(new SettingsMenuDisplay(game)); // non-overlay (page-style)
