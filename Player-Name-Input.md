# Player Name Input

## Overview
A modal dialog for capturing the player's display name before starting a new game.  
Aligns with UI style defined in `SimpleUI`, supports keyboard (Enter/ESC) and validation.

## User Story
- As a player, I want to enter my name before the game starts so that my progress and leaderboard entries are attributed to me.

## UX Spec
- **Entry point**: From *Homepage Main Menu* → `New Game`.
- **Component**: `PlayerNameInputDialog`
- **Layout**:
  - Title: “Enter Your Name”
  - Description: “Please enter your name to start the game:”
  - TextField (placeholder: “Your name here…”, max length 20, centered)
  - Buttons: `Start Game` (primary), `Cancel` (secondary)
- **Keyboard**:
  - `Enter`: confirm
  - `ESC`: cancel
  - Auto-focus on the TextField when dialog is shown
- **Validation**:
  - Non-empty, length `1..20`
  - Error state: red hint & red border, message text shows the reason
- **Error States**
  - Empty → “Please enter a name!”
  - Too long → “Name is too long! Maximum 20 characters.”

## Behaviour / Flow
1. Player clicks `New Game`.
2. Show `PlayerNameInputDialog`.
3. On confirm:
   - Persist name into `PlayerProfileService` (or `SaveService`).
   - Transition to `Game Area` (or the next screen).
4. On cancel: close dialog, stay in current screen.

## Dependencies

SimpleUI styles (fonts, drawables)

ServiceLocator:

PlayerProfileService (or an equivalent service) to store playerName

ScreenManager/navigation to proceed after confirmation

### Integration (example)
```java
// in MainMenuScreen (or wherever you handle "New Game")
new PlayerNameInputDialog(new PlayerNameInputDialog.PlayerNameCallback() {
  @Override public void onNameConfirmed(String playerName) {
    // Persist
    ServiceLocator.getPlayerProfile().setPlayerName(playerName); // or SaveService
    // Navigate
    screenManager.pushScreen("game", "fade");
  }
  @Override public void onNameCancelled() {
    // no-op or analytics
  }
}).show(stage);



