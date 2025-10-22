The provided game contains support for user settings, which are accessible through the Settings screen.

## Key Components
- `UserSettings`: Contains functionality for loading, storing, and applying settings.
- `SettingsMenuDisplay`: Logic for the Settings screen, which shows how to work with UserSettings.

## Functionalities
- Vysnc and FPS adjustments
- Music sliders
- SoundEffect sliders
- UI Scaling for UI components
- Neon green removal - Light orange recolo
## Usage Guidelines
For Players : 
- Adjust Music Volume slider to control background music level.
- Adjust Sound Volume slider to control sound effects level.
- Adjust UI components scaling using the Ui slider
- Increase or decrease FPS
- Changes apply immediately - no need to restart the game.
- Settings are automatically saved and restored next time you play.

## Common Questions
**I changed my resolution and now I can't see the game! How do I get back?**

You can manually modify your settings file. This is stored in your **home directory** under `DECO2800Game/settings.json`.
On Windows, this would likely be `C:/Users/[username]/DECO2800Game/settings.json`.
You can manually make changes in the file, or delete it to revert to default settings.

**The game runs too slow on my computer, what should I do?**

The purpose of the settings menu is to let you adjust your graphics to keep the game running smoothly. Try:
- Lowering the FPS cap to 30. This controls how fast the game tries to run.
- Lowering your resolution (if running in fullscreen).

## UML Diagram

This diagram depicts the workflow of thwe game's settings menus.

<img width="588" height="2070" alt="image" src="https://github.com/user-attachments/assets/c0df0d6f-482e-484c-a5bb-aeb1cbb836da" />





