The provided game contains support for user settings, which are accessible through the Settings screen.

## Key Components
- `UserSettings`: Contains functionality for loading, storing, and applying settings.
- `SettingsMenuDisplay`: Logic for the Settings screen, which shows how to work with UserSettings.

## Common Questions
**I changed my resolution and now I can't see the game! How do I get back?**

You can manually modify your settings file. This is stored in your **home directory** under `DECO2800Game/settings.json`.
On Windows, this would likely be `C:/Users/[username]/DECO2800Game/settings.json`.
You can manually make changes in the file, or delete it to revert to default settings.

**The game runs too slow on my computer, what should I do?**

The purpose of the settings menu is to let you adjust your graphics to keep the game running smoothly. Try:
- Lowering the FPS cap to 30. This controls how fast the game tries to run.
- Lowering your resolution (if running in fullscreen).


## Assets
- <a href=https://github.com/UQcsse3200/2025-studio-4/commit/c25f04b9ac343bb59cb2a8152263cd75771d82b3 style="color:blue;">New Setting Screen</a>

## UML Diagram

This diagram depicts the workflow of thwe game's settings menus.

<img width="588" height="2070" alt="image" src="https://github.com/user-attachments/assets/c0df0d6f-482e-484c-a5bb-aeb1cbb836da" />


## Additional Functionalities
- Difficulty Options
- Language Settings
- Audio (Music and Game sound effect) sliders
- Speed up and slow down the gameplay using the UI settings, this will allow players to choose their pace of play.


