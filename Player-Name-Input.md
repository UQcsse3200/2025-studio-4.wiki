# Player Name Input


## Overview
A modal dialog for capturing the player's display name before starting a new game.  
This system integrates with `PlayerNameService` via the `ServiceLocator` and is used across the game for displaying player names in leaderboards and other UI elements.  
The dialog follows the `SimpleUI` style, provides input validation, and supports keyboard shortcuts (`Enter` to confirm).

---

## User Story
- As a player, I want to enter my name before the game starts so that my progress, scores, and leaderboard entries are associated with me.

---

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

---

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

---

## Implementation Details

`NameInputDialog` is a subclass of LibGDX’s `Dialog` and is built using Scene2D UI components.  
It uses a `TextField` for input, `Label` for error messages, and `TextButton`s for confirm/cancel actions.  
The dialog automatically centers itself on the current stage and focuses the text field when shown.

```java
public class NameInputDialog extends Dialog {
  private TextField nameField;
  private TextButton confirmButton;
  private Label errorLabel;
  private PlayerNameService playerNameService;

  public NameInputDialog(String title, WindowStyle style, NameInputCallback callback) {
      super(title, style);
      this.playerNameService = ServiceLocator.getPlayerNameService();
      this.callback = callback;
      createContent();
  }
}
```


## Example: Validation Logic

Below is the validation and confirmation logic in `confirmName()`.

```java
private void confirmName() {
    String name = nameField.getText().trim();

    if (name.isEmpty()) {
        showError("Please enter a name");
        return;
    }

    if (name.length() < 2) {
        showError("Name must be at least 2 characters");
        return;
    }

    if (name.length() > 20) {
        showError("Name must be less than 20 characters");
        return;
    }

    if (!name.matches("^[a-zA-Z0-9\\s]+$")) {
        showError("Name can only contain letters, numbers, and spaces");
        return;
    }

    // Input valid — save and close
    playerNameService.setPlayerName(name);
    logger.info("Player name confirmed: {}", name);
    hide();

    if (callback != null) {
        callback.onNameConfirmed(name);
    }
}
```

## Example: ECS Integration

⚠️ Avoid using threads or sleep delays to control when to show the dialog.
Instead, use ECS-style updates to track timing and trigger the dialog once a condition is met.
Key Idea:
Use update() to check conditions per frame.
This avoids blocking the main thread and keeps the game responsive.
```java
class NamePromptComponent extends Component {
    private boolean shown = false;

    @Override
    public void update() {
        if (!shown && cutsceneFinished()) {
            new NameInputDialog(
                "Player Name",
                SimpleUI.windowStyle(),
                name -> {
                    ServiceLocator.getPlayerNameService().setPlayerName(name);
                    logger.info("Name saved: {}", name);
                }
            ).show(ServiceLocator.getStage());
            shown = true;
        }
    }

    private boolean cutsceneFinished() {
        return ServiceLocator.getTimeSource().getTime() > 5000L; // Example condition
    }
}
```
