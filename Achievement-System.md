# Achievement System

##  Overview

The Achievement System is a comprehensive game feature that tracks and rewards player accomplishments. 
### Visual Update (v2.0)
In this version, the Achievement interface received a major visual update:
- Unified **book-style buttons** across all menu sections (Enemies, Currencies, Towers, Achievements, Heroes)
- Consistent **texture rendering** using `createCustomButtonStyle()` method
- Added **semi-transparent lock effect** for locked achievements
- Improved **achievement pop-up** display during victory screen
<img width="700" height="450" alt="dab6633e932941e4a8c3988fafd81326" src="https://github.com/user-attachments/assets/a494e4c2-70ba-4a91-ac3f-b239e8ed577d" />

*Figure: The in-game Achievement Dialog displaying unlocked achievements.* 

<img width="700" height="450" alt="029e30666a7eedb1838d6bd5581a5303" src="https://github.com/user-attachments/assets/52cdadc4-1881-4da6-97dd-fb0458b4f55f" />

*Figure: The achievement pop-up display after victory.*
### Key Features

1. **5 Unique Achievements**:
   - 🏆 **Tough Survivor**: Complete any wave in the game
   - ⚡ **Speed Runner**: Defeat 5 enemies in a single game
   - ⚔️ **Slayer**: Defeat 20 enemies in a single game
   - 🎯 **Perfect Clear**: Win the game
   - 🎮 **Participation**: Play your first game

2. **Persistent Achievement Tracking**: Achievements remain unlocked across game sessions
3. **Interactive UI**: Click achievements to view unlock conditions
4. **Visual States**: 
- Dynamic visual feedback: locked achievements are displayed with 40% opacity, while unlocked ones use full-color textures
- Consistent hover and press feedback using unified NinePatch coloring

---



## ** UML Diagram**


![微信图片_20251023032419_8604_27](https://github.com/user-attachments/assets/4c50c91b-55c9-4325-bd91-e6dc1b6212f0)



---

## 🔑 Key Code Components

### 1. AchievementService.java

**Location**: `source/core/src/main/com/csse3200/game/services/AchievementService.java`

**Purpose**: Core service managing achievement state

```java
public class AchievementService {
    // Achievement IDs
    public static final String TOUGH_SURVIVOR = "tough_survivor";
    public static final String SPEED_RUNNER = "speed_runner";
    public static final String SLAYER = "slayer";
    public static final String PERFECT_CLEAR = "perfect_clear";
    public static final String PARTICIPATION = "participation";
    
    private final Map<String, Boolean> unlockedAchievements;
    
    public void unlockAchievement(String achievementId) {
        if (unlockedAchievements.containsKey(achievementId)) {
            if (!unlockedAchievements.get(achievementId)) {
                unlockedAchievements.put(achievementId, true);
                logger.info("Achievement unlocked: {}", achievementId);
            }
        }
    }
    
    public boolean isUnlocked(String achievementId) {
        return unlockedAchievements.getOrDefault(achievementId, false);
    }
}
```

**Key Methods**:
- `unlockAchievement(String id)`: Unlocks a specific achievement
- `isUnlocked(String id)`: Checks if achievement is unlocked
- `getUnlockedCount()`: Returns number of unlocked achievements
- `resetAchievements()`: Resets all achievements to locked state

---

### 2. ServiceLocator Integration

**Location**: `source/core/src/main/com/csse3200/game/services/ServiceLocator.java`

**Purpose**: Provides global access to AchievementService

```java
// Registration (in GdxGame.java)
ServiceLocator.registerAchievementService(new AchievementService());

// Access anywhere
AchievementService achievementService = ServiceLocator.getAchievementService();
```

**Critical**: Service is registered **once** in `GdxGame.create()` to ensure persistence

---

### 3. Achievement Unlock Logic

**Location**: `source/core/src/main/com/csse3200/game/components/maingame/MainGameActions.java`

**Purpose**: Automatically unlocks achievements on game victory

```java
private void unlockAchievementsOnVictory() {
    AchievementService achievementService = ServiceLocator.getAchievementService();
    
    if (achievementService != null) {
        // Perfect Clear - Win the game
        achievementService.unlockAchievement(AchievementService.PERFECT_CLEAR);
        
        // Enemy-based achievements
        int enemiesDefeated = ForestGameArea.NUM_ENEMIES_DEFEATED;
        
        if (enemiesDefeated >= 5) {
            achievementService.unlockAchievement(AchievementService.SPEED_RUNNER);
        }
        
        if (enemiesDefeated >= 20) {
            achievementService.unlockAchievement(AchievementService.SLAYER);
        }
        
        // Tough Survivor & Participation
        achievementService.unlockAchievement(AchievementService.TOUGH_SURVIVOR);
        achievementService.unlockAchievement(AchievementService.PARTICIPATION);
    }
}
```

**Unlock Conditions**:
- Called in `onVictory()` method when player wins
- Checks enemy defeat count for conditional achievements
- Always unlocks base achievements (Perfect Clear, Tough Survivor, Participation)

---

### 4. Achievement Dialog

**Location**: `source/core/src/main/com/csse3200/game/ui/AchievementDialog.java`

**Purpose**: Displays achievement details when clicked from main menu

```java
private static final String[] ACHIEVEMENT_IMAGES = {
    "images/tough survivor.jpg",
    "images/speed runner.jpg",
    "images/slayer.jpg",
    "images/perfect clear.jpg",
    "images/participation.jpg"
};

private static final String[] ACHIEVEMENT_CONDITIONS = {
    "Complete any wave in the game",
    "Defeat 5 enemies in a single game",
    "Defeat 20 enemies in a single game",
    "Win the game",
    "Play your first game!"
};
```

**Features**:
- Grid layout displaying 5 achievement cards
- Click on achievement to view unlock condition
- Scrollable interface for easy navigation

---

### 5. Ranking Popup Integration

**Location**: `source/core/src/main/com/csse3200/game/ui/leaderboard/LeaderboardPopup.java`

**Purpose**: Shows achievement status in ranking screen

```java
private void createAchievementSection() {
    AchievementService achievementService = ServiceLocator.getAchievementService();
    
    for (int i = 0; i < achievementIds.length; i++) {
        Image achievementIcon = createAchievementIcon(
            achievementImages[i], 
            achievementService.isUnlocked(achievementIds[i])
        );
        achievementTable.add(achievementIcon).size(80, 80).pad(5);
    }
}

private Image createAchievementIcon(String imagePath, boolean unlocked) {
    Image image = new Image(texture);
    
    if (!unlocked) {
        // Locked: grayscale with reduced opacity
        image.setColor(0.5f, 0.5f, 0.5f, 0.6f);
    } else {
        // Unlocked: golden tint
        image.setColor(1.2f, 1.1f, 0.8f, 1f);
    }
    
    return image;
}
```

**Visual States**:
- **Locked**: Gray (RGB: 0.5, 0.5, 0.5, Alpha: 0.6)
- **Unlocked**: Golden (RGB: 1.2, 1.1, 0.8, Alpha: 1.0)

---
## 🧱 UI Style Consistency Fix

**Location:** `source/core/src/test/ACHIEVEMENT_BUTTON_CONSISTENCY_FIX.md`  
**Purpose:** Ensures that all book-style buttons share consistent design and behavior.

### Summary of Fix
- Unified font and NinePatch color setup in `createCustomButtonStyle()`
- Applied safe texture loading with exception handling
- Added transparency effect for locked achievements
- Ensured hover/pressed state consistency across all menu buttons

### Sample Code
```java
if (isLocked) {
    button.setColor(1f, 1f, 1f, 0.4f); // 40% opacity
}

```



## 📊 User Flow Diagrams

### Flow 1: Viewing Achievements from Main Menu
![微信图片_20251008225708_7130_27](https://github.com/user-attachments/assets/c8672321-2a7b-4329-8fdb-7093df290f17)




### Flow 2: Achievement Unlock Process
![微信图片_20251008223200_7120_27](https://github.com/user-attachments/assets/e2a5c4cf-a32d-43b9-91d3-f8e18e608fdd)



### Flow 3: Achievement Display in Ranking

<img width="400" height="600" alt="image" src="https://github.com/user-attachments/assets/b8d0295d-53a5-4b60-ab02-910f761d9612" />



---


## 🔄 Data Flow

![微信图片_20251008221754_7118_27](https://github.com/user-attachments/assets/3d17c862-c338-49f0-9495-dd914e3044ee)


---

## 🧪 Testing Scenarios

### Test 1: First-Time Player
1. Start new game
2. Win the game (defeat < 5 enemies)
3. Return to main menu → Click Ranking
4. **Expected**: Participation, Perfect Clear, Tough Survivor unlocked (golden)

### Test 2: Experienced Player
1. Start new game
2. Defeat 20+ enemies and win
3. Return to main menu → Click Ranking
4. **Expected**: All 5 achievements unlocked (golden)

### Test 3: Achievement Dialog
1. Main menu → Click Achievement button
2. Click any achievement icon
3. **Expected**: Popup shows achievement name and unlock condition

### Test 4: Persistence Check
1. Win game (unlock achievements)
2. Return to main menu
3. Click Ranking → Verify achievements are golden
4. Start new game → Quit to menu
5. Click Ranking again
6. **Expected**: Previously unlocked achievements remain golden

---


##  Code Maintenance

### Adding New Achievements

1. **Define ID in AchievementService**:
```java
public static final String NEW_ACHIEVEMENT = "new_achievement";
```

2. **Initialize in constructor**:
```java
unlockedAchievements.put(NEW_ACHIEVEMENT, false);
```

3. **Add unlock logic** in appropriate location (e.g., MainGameActions)

4. **Update UI arrays** in AchievementDialog and LeaderboardPopup:
```java
private static final String[] ACHIEVEMENT_IMAGES = {
    // ... existing,
    "images/new_achievement.jpg"
};
```

5. **Add asset file** to `source/core/assets/images/`

---
## 🧭 Summary

The Achievement System adds a rewarding progression layer to the Tower Defense game, motivating players through visual feedback and persistent tracking.  
It integrates seamlessly with the main menu, ranking popup, and game logic, ensuring that achievements reflect true player milestones.

Through the use of a global `AchievementService` and `ServiceLocator` pattern, the system maintains consistency across sessions and provides a scalable foundation for future extensions.  
The intuitive UI design — from the Achievement Dialog to the Ranking screen — enhances the overall player experience and game polish.
This update (v2.0) unifies the Achievement UI design with other game systems and lays the foundation for future integration with the **Ranking System**.


