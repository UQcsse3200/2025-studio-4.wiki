#  Player Name & Avatar Selection System

---

##  Overview  

The **Player Name & Avatar Selection System** allows players to personalize their in-game identity before starting the game.  
It combines **name input** and **avatar selection** in a unified ECS-based UI screen integrated into the **Main Menu**.  

It allows players to input their name and choose an avatar before beginning the game, ensuring their profile is consistently used across leaderboard and achievements.

<img width="468" height="671" alt="57992e6e640485dc8c4bd286a7d35d25" src="https://github.com/user-attachments/assets/3de1e74e-3a3c-4bc2-9c5d-1ab7f8fd9bdb" />



Players can:  
- Enter their display name.  
- Choose one of four avatars.  
- See their avatar and name displayed together in-game.  


![微信图片_20251009115141_7198_27](https://github.com/user-attachments/assets/3f4fe536-5743-4539-b8af-f33db17a7718)


---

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