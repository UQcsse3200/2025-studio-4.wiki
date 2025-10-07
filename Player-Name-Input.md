# Player Name Input

## Overview
A modal dialog for capturing the player's display name before starting a new game.  
This system integrates with `PlayerNameService` via the `ServiceLocator` and is used across the game for displaying player names in leaderboards and other UI elements.  
The dialog follows the `SimpleUI` style, provides input validation, and supports keyboard shortcuts (`Enter` to confirm).

## User Story
- As a player, I want to enter my name before the game starts so that my progress, scores, and leaderboard entries are associated with me.

## UX Spec
- **Entry point:** Automatically appears after the opening cutscene finishes (or from *Main Menu → New Game* in future).
- **Component:** `NameInputDialog`
- **Layout:**
  - Title: “Enter Your Name”
  - TextField (placeholder: “Enter your name…”, max length 20)
  - Buttons: `Confirm` (primary), `Cancel` (secondary)
  - Inline error label in red under the text field
- **Keyboard:**
  - `Enter`: confirm name
  - Auto-focus on the TextField when dialog is shown
- **Validation:**
  - Name cannot be empty
  - Length: 2–20 characters
  - Only letters, numbers, and spaces are allowed (`^[a-zA-Z0-9\\s]+$`)
- **Error States:**
  - Empty → “Please enter a name”
  - Too short → “Name must be at least 2 characters”
  - Too long → “Name must be less than 20 characters”
  - Invalid characters → “Name can only contain letters, numbers, and spaces”

## Behaviour / Flow
1. Game finishes opening cutscene.  
2. `OpeningCutsceneScreen` calls `showNameInputDialog()`.  
3. `NameInputDialog` is shown:
   - Player types in name.
   - Input is validated in real time when pressing **Enter** or clicking **Confirm**.
4. On confirmation:
   - The name is saved in `PlayerNameService` via `ServiceLocator`.
   - The dialog closes and the game continues.
5. On cancel:
   - The dialog closes and keeps the default name `"Player"`.
6. Other systems (e.g., `LeaderboardService`) access the player name from `PlayerNameService`.

## Dependencies
- **UI Styling:** `SimpleUI` (fonts, button styles, drawables)
- **Services:**
  - `ServiceLocator` — global registration
  - `PlayerNameService` — stores and retrieves player name
- **Game Flow:**
  - `OpeningCutsceneScreen` — shows the dialog after the cutscene
  - `InMemoryLeaderboardService` — retrieves player name for leaderboard display

## Integration Example
> ⚠️ **Do not use blocking or threaded input.**
>
> The name dialog runs inside LibGDX's main render loop.  
> Avoid using `Thread.sleep()` or creating parallel threads for delays or waiting for input.  
> Instead, handle timing and state within the `update()` loop or callback events.

For example:
```java
@Override
public void update() {
    if (!dialogShown && cutsceneFinished) {
        showNameInputDialog();
        dialogShown = true;
    }
}

### Example: Name Validation Logic

The following code shows how the player's input is validated before saving:

```java
private void confirmName() {
    String name = nameField.getText().trim();

    if (name.isEmpty()) {
        showError("Please enter a name");
        return;
    }

    if (name.length() < 2 || name.length() > 20) {
        showError("Name must be 2–20 characters long");
        return;
    }

    if (!name.matches("^[a-zA-Z0-9\\s]+$")) {
        showError("Name can only contain letters, numbers, and spaces");
        return;
    }

    playerNameService.setPlayerName(name);
    logger.info("Player name confirmed: {}", name);
    hide();
}

### OpeningCutsceneScreen
```java
private void showNameInputDialog() {
  if (ServiceLocator.getPlayerNameService() == null) {
    ServiceLocator.registerPlayerNameService(new PlayerNameService());
  }

  NameInputDialog dialog = new NameInputDialog(
      "Player Name",
      SimpleUI.windowStyle(),
      new NameInputDialog.NameInputCallback() {
        @Override
        public void onNameConfirmed(String name) {
          ServiceLocator.getPlayerNameService().setPlayerName(name);
          logger.info("Player name confirmed: {}", name);
          // Continue to next screen
        }

        @Override
        public void onNameCancelled() {
          logger.debug("Player name input cancelled");
        }
      });

  dialog.show(stage);
}
### Example: Display NameInputDialog After Cutscene

```java
class NamePromptComponent extends Component {
    private boolean shown = false;

    @Override
    public void update() {
        if (!shown && cutsceneFinished()) {
            new NameInputDialog("Player Name", SimpleUI.windowStyle(), name -> {
                ServiceLocator.getPlayerNameService().setPlayerName(name);
                System.out.println("Name saved: " + name);
            }).show(ServiceLocator.getStage());
            shown = true;
        }
    }

    private boolean cutsceneFinished() {
        return ServiceLocator.getTimeSource().getTime() > 5000L; // Example delay
    }
}