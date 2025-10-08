# Player Name Input

---

##  Overview
A **UIComponent-based player name input screen**, shown in the **Main Menu** before starting the game.  
It replaces the old `PlayerNameInputDialog` and provides a cleaner ECS-style integration with automatic service registration and event triggering.

---

##  User Story
> As a player, I want to enter my name before starting the game  
> so that my score and leaderboard entries are associated with me.

---

##  Design Summary

| Aspect | Description |
|--------|--------------|
| **Component** | `PlayerNameInputComponent` |
| **Type** | `UIComponent` (attached to MainMenu entity) |
| **Purpose** | Capture player’s display name, register `PlayerNameService`, and notify game start |
| **Replacement** | Replaces `PlayerNameInputDialog` (Dialog-based old UI) |
| **Style** | Uses `flat-earth-ui.json` skin |
| **Flow** | Display → Input name → Save → Trigger `"playerNameConfirmed"` |

---

##  UI Layout Spec

| Element | Description |
|----------|--------------|
| **Title** | “Enter Your Name” (white, title style) |
| **Instruction** | “Please enter your name for the leaderboard” (light gray) |
| **Input Field** | `TextField`, placeholder `"Your Name"`, max 20 chars |
| **Button** | `"Start Game"` — confirms input |
| **Default Name** | `"Player"` if field left empty |
| **Keyboard Focus** | Auto-focus on `nameField` when shown |
| **Error Handling** | Simplified — only replaces empty input with default name |

---

##  Behaviour / Flow

1. The Main Menu screen initializes the `PlayerNameInputComponent`.
2. Component checks if `PlayerNameService` exists — if not, registers `PlayerNameServiceImpl`.
3. Displays name input UI (title, instruction, text field, and button).
4. When player clicks **Start Game**:
   - Reads and trims input text.
   - If empty → sets name to `"Player"`.
   - Saves it via `PlayerNameService.setPlayerName(name)`.
   - Triggers ECS event `"playerNameConfirmed"`.
5. Main Menu (or Game Controller) listens for this event to transition into the game.
<img width="400" height="600" alt="fbc9e755ca829b8fabeb30f4335b0439" src="https://github.com/user-attachments/assets/b4f2f7a6-5572-446c-812e-defbfbc33cbc" />


---
## 🧩 Implementation Details

### 1. Core Logic — Name Handling
This section defines how the player's name is processed and stored.

- Reads the input from `TextField`.
- If the field is empty, assigns default name `"Player"`.
- Logs the name for debugging.
- Stores the name globally via `PlayerNameService`.
- Triggers ECS event `"playerNameConfirmed"` to start the game transition.

```java
private void handleNameConfirm() {
    String playerName = nameField.getText().trim();

    if (playerName.isEmpty()) {
        playerName = "Player";
        logger.info("No name entered, using default: {}", playerName);
    }

    ServiceLocator.getPlayerNameService().setPlayerName(playerName);
    logger.info("Player name set to: {}", playerName);

    // Notify game logic
    entity.getEvents().trigger("playerNameConfirmed", playerName);
}
```
### 2. Service Registration

Ensures that the player name service exists globally before the component starts.
This prevents NullPointerException when other systems try to access the player name.
```java
if (ServiceLocator.getPlayerNameService() == null) {
    ServiceLocator.registerPlayerNameService(new PlayerNameServiceImpl());
}
```

### 3. UI Structure

Uses LibGDX Table layout to arrange UI elements vertically.
The design centers the title, instruction, text field, and confirmation button neatly on the screen.
```java
table = new Table();
table.setFillParent(true);

table.add(titleLabel).padBottom(20).row();
table.add(instructionLabel).padBottom(15).row();
table.add(nameField).width(300).height(40).padBottom(20).row();
table.add(confirmButton).width(200).height(50);
```

### 4. Integration with Main Menu Screen

The main menu listens for the "playerNameConfirmed" event.
Once triggered, it transitions the player into the main gameplay scene.
```java
entity.getEvents().addListener("playerNameConfirmed", (String name) -> {
    logger.info("Starting game with player: {}", name);
    screenManager.pushScreen("game", "fade");
});
```
---


## 🧭 Developer Notes

- Keep the **Dialog version** only if you plan to support **renaming** or **editing name** during gameplay.
- For startup flow, always prefer `PlayerNameInputComponent` — it integrates cleanly with ECS.
- Ensure `PlayerNameServiceImpl` is registered before leaderboard or score logic runs.
- Component can be shown/hidden via:
  ```java
  component.show();
  component.hide();
  ```

---

##  Summary

This system connects UI, service registration, and ECS event handling to ensure:

* Player name persistence across the game

* Clean communication between UI and game logic

* Safe initialization without service dependency errors
