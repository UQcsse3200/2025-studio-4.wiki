# Game Over & Leaderboard Integration

**Class:** `MainGameOver`  
This component is responsible for rendering the Game Over screen, allowing players to:

- Enter their name
- Submit their score to the leaderboard
- Restart the game or return to the main menu

---

##  Features Implemented

### 1. Display Game Over Screen
- Renders a full-screen Game Over background (`Game_Over.png`)
- Uses a `Table` layout to organize UI components

### 2. Player Name Input
- A `TextField` allows the player to enter their name
- Default name is `"Player"` if the field is left empty

### 3. Score Retrieval
- Iterates over all entities to find the `PlayerScoreComponent`
- Extracts total score using `scoreComponent.getTotalScore()`

###  4. Submit Score to Leaderboard
- Calls `LeaderboardService.addEntry(playerName, finalScore)`
- Fetches updated leaderboard entries via `getEntries(query)`
- Persists leaderboard data using `SaveGameService.save("leaderboard", entries)`

###  5. Interactive Buttons
- `"Restart Game"` button triggers `"restart"` event
- `"Main Menu"` button triggers `"gameover"` event
- Both buttons save the score before triggering transitions

###  6. Custom Button Styling
- Styled with `NinePatchDrawable` using `Main_Game_Button.png`
- Includes visual effects for normal, hover, and pressed states

---

##  Dependencies

- `PlayerScoreComponent` – retrieves score
- `ServiceLocator.getLeaderboardService()` – manages leaderboard logic
- `ServiceLocator.getSaveGameService()` – persists leaderboard entries
- `segoe_ui` font – used in button styling

---

##  saveScore() Implementation

```java
private void saveScore(String playerName, int finalScore) {
    LeaderboardService leaderboard = ServiceLocator.getLeaderboardService();
    SaveGameService saveGameService = ServiceLocator.getSaveGameService();

    if (leaderboard != null && saveGameService != null) {
        leaderboard.addEntry(playerName, finalScore);

        LeaderboardService.LeaderboardQuery query = new LeaderboardService.LeaderboardQuery(0, 100, false);
        List<LeaderboardService.LeaderboardEntry> entries = leaderboard.getEntries(query);

        saveGameService.save("leaderboard", entries);

        logger.info("Score {} submitted and saved for player '{}'", finalScore, playerName);
    } else {
        logger.warn("Leaderboard or SaveGameService not available, score not saved.");
    }
}
```

---

##  Suggested Tests

- ☑️ Kill enemies → verify score increases
- ☑️ Enter name → verify name is stored
- ☑️ Submit → score saved and visible in leaderboard
- ☑️ Restart game → no crash, score resets
- ☑️ Main menu → returns and leaderboard updates

---

##  To Do (Optional Features)

- [ ] Sort leaderboard by score
- [ ] Show top 10 players
- [ ] Save player name in settings
- [ ] Highlight current player's score in leaderboard

---

 **Maintainer:** Ziqin Sun, Qingzhe Tao
 **Last updated:** 18 Sep 2025