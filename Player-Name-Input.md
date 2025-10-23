#  Player Name & Avatar Selection System

---

##  Overview (2.0)
The **Player Name & Avatar Selection System** allows players to personalize their in-game identity before starting the game.  
It combines **name input** and **avatar selection** in a unified ECS-based UI screen integrated into the **Main Menu**.  

It allows players to input their name and choose an avatar before beginning the game, ensuring their profile is consistently used across leaderboard and achievements.

This update refines the **Player Name & Avatar Selection System** UI for better visual consistency with the overall Tower Defense aesthetic.  
The new version introduces **Segoe UI font**, a **custom parchment-style background**, and updated **button and layout styles** for improved readability and elegance.

| Version | Visual Comparison |
|----------|------------------|
| **v1 (Before)** | Used default bitmap font and flat grey window background |
| **v2 (Now)** | Uses *Segoe UI* font, enhanced brown parchment background, and orange button theme |


<img width="800" height="560" alt="3932c9f7e41c5cc9ef30834a90bb3511" src="https://github.com/user-attachments/assets/5afcfd78-0af0-4f0d-8a46-a0d0e815dd41" />



Players can:  
- Enter their display name.  
- Choose one of four avatars.  
- See their avatar and name displayed together in-game.  

### **UML diagram**

```mermaid
classDiagram
direction LR

class NameInputDialog {
  +createContent() void
  -contentTable : Table
  -confirmButton : TextButton
  -cancelButton  : TextButton
  -titleStyle    : LabelStyle
  -loadBackground() void
}

class PlayerNameInputComponent {
  +showDialog() void
  -selectedAvatarId : String
  -handleProfileConfirm() void
}

class PlayerAvatarService {
  <<interface>>
  +setPlayerAvatar(avatarId String) void
  +getPlayerAvatar() String
  +getAvailableAvatars() String[]
  +getAvatarImagePath(avatarId String) String
  +getAvatarDisplayName(avatarId String) String
}

class PlayerAvatarServiceImpl {
  -playerAvatar : String
  -DEFAULT_AVATAR : String
  -AVAILABLE_AVATARS : String[]
  -AVATAR_IMAGE_PATHS : String[]
  +setPlayerAvatar(avatarId String) void
  +getPlayerAvatar() String
  +getAvailableAvatars() String[]
  +getAvatarImagePath(avatarId String) String
  +getAvatarDisplayName(avatarId String) String
}

class PlayerNameService {
  <<interface>>
  +setPlayerName(name String) void
  +getPlayerName() String
}

class ServiceLocator {
  +getPlayerNameService() PlayerNameService
  +registerPlayerNameService(svc PlayerNameService) void
  +getPlayerAvatarService() PlayerAvatarService
  +registerPlayerAvatarService(svc PlayerAvatarService) void
  +getResourceService() ResourceService
  +getSkin() Skin
}

class ResourceService {
  +getAsset(path String, type Class~T~) T
}

class MinimalSkinFactory {
  +create() Skin
  -addSegoeUiFont(skin Skin) void
}

NameInputDialog --> ServiceLocator : uses
NameInputDialog ..> ResourceService : load background
NameInputDialog ..> Skin : get "segoe_ui" font
MinimalSkinFactory --> ServiceLocator : uses
MinimalSkinFactory ..> Skin : add "segoe_ui"

PlayerNameInputComponent --> NameInputDialog : creates/controls
PlayerNameInputComponent --> ServiceLocator : uses
PlayerNameInputComponent ..> PlayerNameService : save name
PlayerNameInputComponent ..> PlayerAvatarService : save avatar

PlayerAvatarServiceImpl ..|> PlayerAvatarService

```


---

## 🖼️ Background Integration

Introduced new parchment-style texture:
images/name system background.png

The dialog background is now dynamically scaled using TextureRegionDrawable.

If loading fails, the background gracefully falls back to the theme’s solid color.
```java
try {
    Texture bgTexture = ServiceLocator.getResourceService()
        .getAsset("images/name system background.png", Texture.class);
    TextureRegionDrawable drawable = new TextureRegionDrawable(new TextureRegion(bgTexture));
    drawable.setMinWidth(0);
    drawable.setMinHeight(0);
    contentTable.setBackground(drawable);
} catch (Exception e) {
    logger.warn("Failed to load name system background, using default", e);
    contentTable.setBackground(SimpleUI.solid(Theme.WINDOW_BG));
}
```
## Button & Layout

Unified button style via UIStyleHelper.orangeButtonStyle() for consistency with main menu.

Added extra top padding to center dialog content.

Changed title text color to black for better visibility on the new background.

Reduced redundant dark/light button variants — simplified visual hierarchy.
```java
TextButton.TextButtonStyle buttonStyle = UIStyleHelper.orangeButtonStyle();
confirmButton = new TextButton("Confirm", buttonStyle);
cancelButton = new TextButton("Cancel", buttonStyle);

// Adjust padding and alignment
contentTable.pad(Theme.PAD * 3, Theme.PAD, Theme.PAD, Theme.PAD);
```

## Font System
- Added **Segoe UI** font via `MinimalSkinFactory` for consistent style across UI dialogs.
- Replaced all `"default"` fonts in `NameInputDialog` with `"segoe_ui"`.
- Added fallback to `"default"` font if Segoe UI fails to load (ensures CI compatibility).

```java
Label.LabelStyle titleStyle = new Label.LabelStyle(
    getSkin().getFont("segoe_ui"), Color.BLACK);
```

## User Story  

> As a player, I want to enter my name and select an avatar before starting the game,  
> so that my leaderboard and achievements show my personalized identity.  

---

## 🧩 Design Summary  

| Aspect | Description |
|--------|--------------|
| **Component** | `PlayerNameInputComponent` |
| **Service** | `PlayerAvatarService`, `PlayerNameService` |
| **Purpose** | Collect player name and avatar selection before gameplay |
| **Integration** | Registers both `PlayerNameServiceImpl` and `PlayerAvatarServiceImpl` globally |
| **Output Event** | `"playerProfileConfirmed"` → triggers game start |
| **Default Behavior** | If no name or avatar selected, defaults to `"Player"` and `"avatar_1"` |

---

## 🖥️ UI Layout  

| Element | Description |
|----------|--------------|
| **Title** | “Create Your Character” |
| **Name Field** | Input text field, placeholder `"Enter Your Name"` |
| **Avatar Grid** | 2×2 layout showing four avatars |
| **Selection Highlight** | Red outline around selected avatar |
| **Buttons** | `"Confirm"` and `"Cancel"` |
| **Default Avatar** | The first avatar (“Knight”) is selected by default |

# 
---

##  Behaviour Flow  

![微信图片_20251009115141_7198_27](https://github.com/user-attachments/assets/3f4fe536-5743-4539-b8af-f33db17a7718)


1. The main menu creates the `PlayerNameInputComponent`.  
2. Both name and avatar services are initialized:  
   ```java
   if (ServiceLocator.getPlayerNameService() == null)
       ServiceLocator.registerPlayerNameService(new PlayerNameServiceImpl());
   if (ServiceLocator.getPlayerAvatarService() == null)
       ServiceLocator.registerPlayerAvatarService(new PlayerAvatarServiceImpl());
3.Player enters name and selects an avatar.

4.On Confirm:

   * Empty name → defaults to "Player".

   * Avatar selection saved via PlayerAvatarService.setPlayerAvatar(id).

   * Triggers "playerProfileConfirmed" event with both name and avatar info.

5.Game transitions to main gameplay screen.

## Key Implementation Details
### 1️⃣ PlayerNameInputComponent — Name & Avatar Logic
```java
private void handleProfileConfirm() {
    String playerName = nameField.getText().trim();
    if (playerName.isEmpty()) playerName = "Player";

    // Save name and avatar
    ServiceLocator.getPlayerNameService().setPlayerName(playerName);
    ServiceLocator.getPlayerAvatarService().setPlayerAvatar(selectedAvatarId);

    logger.info("Player: {} with avatar {}", playerName, selectedAvatarId);
    entity.getEvents().trigger("playerProfileConfirmed", playerName, selectedAvatarId);
}
```

### 2️⃣ PlayerAvatarService Interface
```java
public interface PlayerAvatarService {
    void setPlayerAvatar(String avatarId);
    String getPlayerAvatar();
    String[] getAvailableAvatars();
    String getAvatarImagePath(String avatarId);
    String getAvatarDisplayName(String avatarId);
}
```
### 3️⃣ PlayerAvatarServiceImpl
```java
public class PlayerAvatarServiceImpl implements PlayerAvatarService {
    private static final String DEFAULT_AVATAR = "avatar_1";
    private static final String[] AVAILABLE_AVATARS = {"avatar_1", "avatar_2", "avatar_3", "avatar_4"};
    private static final String[] AVATAR_DISPLAY_NAMES = {"Knight", "Mage", "Warrior", "Archer"};
    private static final String[] AVATAR_IMAGE_PATHS = {
        "images/profile1.png", "images/profile2.png", "images/profile3.png", "images/profile4.png"
    };
    private String playerAvatar = DEFAULT_AVATAR;

    @Override
    public void setPlayerAvatar(String avatarId) {
        for (String a : AVAILABLE_AVATARS) {
            if (a.equals(avatarId)) { playerAvatar = avatarId; return; }
        }
        playerAvatar = DEFAULT_AVATAR;
    }

    @Override
    public String getAvatarImagePath(String avatarId) {
        switch (avatarId) {
            case "avatar_2": return AVATAR_IMAGE_PATHS[1];
            case "avatar_3": return AVATAR_IMAGE_PATHS[2];
            case "avatar_4": return AVATAR_IMAGE_PATHS[3];
            default: return AVATAR_IMAGE_PATHS[0];
        }
    }
}
```
Displays both player name and avatar image in the top-left corner during gameplay.

## 🧩 Integration with Leaderboard & Achievement Systems

The selected player name and avatar are stored globally.

The Leaderboard UI retrieves and displays them in ranking entries.

The Achievement UI reuses the same avatar for player identity consistency.

***


## Summary

This system ensures a seamless personalized experience for every player by integrating:

  *  Player Name Input

  *  Avatar Selection

  *  Global ECS Service Registration

  *  Leaderboard & Achievement synchronization

It provides both functional reliability and visual identity across the entire game.

