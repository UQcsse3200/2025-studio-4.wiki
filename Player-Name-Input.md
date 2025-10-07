# Player Name Input (Component Version)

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

---

##  Example: Core Logic

```java
private void handleNameConfirm() {
    String playerName = nameField.getText().trim();

    if (playerName.isEmpty()) {
        playerName = "Player";
        logger.info("No name entered, using default: {}", playerName);
    }

    ServiceLocator.getPlayerNameService().setPlayerName(playerName);
    logger.info("Player name set to: {}", playerName);

    // Notify the game logic that player name has been confirmed
    entity.getEvents().trigger("playerNameConfirmed", playerName);
}
```

---

##  Example: Service Registration

```java
if (ServiceLocator.getPlayerNameService() == null) {
    ServiceLocator.registerPlayerNameService(new PlayerNameServiceImpl());
}
```

> Ensures the service exists globally before the component starts.  
> Prevents `NullPointerException` when other systems access the player name.

---

##  Example: UI Structure

```java
table = new Table();
table.setFillParent(true);

table.add(titleLabel).padBottom(20).row();
table.add(instructionLabel).padBottom(15).row();
table.add(nameField).width(300).height(40).padBottom(20).row();
table.add(confirmButton).width(200).height(50);
```

> Uses LibGDX `Table` layout to center and align UI elements vertically.

---

## 🧭 Integration Example (MainMenuScreen)

```java
entity.getEvents().addListener("playerNameConfirmed", (String name) -> {
    logger.info("Starting game with player: {}", name);
    screenManager.pushScreen("game", "fade");
});
```

> Listens for `"playerNameConfirmed"` and transitions into the main game scene.

---

##  Comparison with Old Dialog Version

| Aspect | Old `PlayerNameInputDialog` | New `PlayerNameInputComponent` |
|--------|-----------------------------|--------------------------------|
| **Type** | Dialog (popup window) | UIComponent (ECS-driven) |
| **Trigger** | Shown by code (`new Dialog().show()`) | Added to main menu entity |
| **Input Validation** | Full (error label, red border) | Simplified (default name fallback) |
| **Service Handling** | Assumes service exists | Registers `PlayerNameServiceImpl` if missing |
| **Integration** | Callback-based | ECS event system |
| **Style** | `SimpleUI.windowStyle()` | `flat-earth-ui.json` |
| **Use Case** | Any scene / popup | Main menu scene only |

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

This component provides a **clean, ECS-friendly player name entry** integrated into the main menu.  
It simplifies setup, ensures service availability, and standardizes how the player name is stored and broadcast to the rest of the game.
#  Player Name Input (Component Version)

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

---

##  Example: Core Logic

```java
private void handleNameConfirm() {
    String playerName = nameField.getText().trim();

    if (playerName.isEmpty()) {
        playerName = "Player";
        logger.info("No name entered, using default: {}", playerName);
    }

    ServiceLocator.getPlayerNameService().setPlayerName(playerName);
    logger.info("Player name set to: {}", playerName);

    // Notify the game logic that player name has been confirmed
    entity.getEvents().trigger("playerNameConfirmed", playerName);
}
```

---

## Example: Service Registration

```java
if (ServiceLocator.getPlayerNameService() == null) {
    ServiceLocator.registerPlayerNameService(new PlayerNameServiceImpl());
}
```

> Ensures the service exists globally before the component starts.  
> Prevents `NullPointerException` when other systems access the player name.

---

## Example: UI Structure

```java
table = new Table();
table.setFillParent(true);

table.add(titleLabel).padBottom(20).row();
table.add(instructionLabel).padBottom(15).row();
table.add(nameField).width(300).height(40).padBottom(20).row();
table.add(confirmButton).width(200).height(50);
```

> Uses LibGDX `Table` layout to center and align UI elements vertically.

---

##  Integration Example (MainMenuScreen)

```java
entity.getEvents().addListener("playerNameConfirmed", (String name) -> {
    logger.info("Starting game with player: {}", name);
    screenManager.pushScreen("game", "fade");
});
```

> Listens for `"playerNameConfirmed"` and transitions into the main game scene.

---

##  Comparison with Old Dialog Version

| Aspect | Old `PlayerNameInputDialog` | New `PlayerNameInputComponent` |
|--------|-----------------------------|--------------------------------|
| **Type** | Dialog (popup window) | UIComponent (ECS-driven) |
| **Trigger** | Shown by code (`new Dialog().show()`) | Added to main menu entity |
| **Input Validation** | Full (error label, red border) | Simplified (default name fallback) |
| **Service Handling** | Assumes service exists | Registers `PlayerNameServiceImpl` if missing |
| **Integration** | Callback-based | ECS event system |
| **Style** | `SimpleUI.windowStyle()` | `flat-earth-ui.json` |
| **Use Case** | Any scene / popup | Main menu scene only |

---

##  Developer Notes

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

This component provides a **clean, ECS-friendly player name entry** integrated into the main menu.  
It simplifies setup, ensures service availability, and standardizes how the player name is stored and broadcast to the rest of the game.
