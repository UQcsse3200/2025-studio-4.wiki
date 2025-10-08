# Point System & Leaderboard Integration

##  Overview
The **Point System** defines how player performance is tracked, calculated, and stored within the game session.  
It connects multiple layers — from in-game events to leaderboard submission — providing a unified flow for **score calculation, ranking, and persistence**.

This module integrates tightly with both gameplay and UI flow:
- Tracks player kills, remaining health, towers, and time.
- Calculates **real-time** and **final** scores.
- Automatically submits scores to the **Leaderboard** after each match (Victory or Game Over).
- Prevents duplicate submissions per session.
- Preserves leaderboard data across playthroughs during the same session.

### 🎮 Example — In-Game Leaderboard Integration

Below is the in-game leaderboard interface showing the connection between the **Point System** and the **Leaderboard UI**.  
<img width="650" height="402" alt="微信图片_20251008172721_752_243" src="https://github.com/user-attachments/assets/1f5654f9-0800-4662-83bb-306a925a78ec" />

When a player finishes a match, the final score is calculated and automatically submitted to the leaderboard.


*Figure: The player's calculated score (3924) is displayed and synchronized with the leaderboard system.*

---

##  Architecture Overview

<img width="400" height="600" alt="微信图片_2025-10-08_184409_703" src="https://github.com/user-attachments/assets/9a5f06f6-fa41-4f66-a6ef-922b826e017e" />

## Core Components
### 1. GameScoreService

Responsible for managing the core logic of point calculation.


✳️ Key Functions

* startNewGame() – Reset score and mark game in progress.

* getCurrentGameScore() – Collects real-time score from PlayerScoreComponent.

* calculateFinalScore(boolean isVictory) – Combines base score with performance bonuses:

   * Kills → getEnemiesKilled()

   * Health → getRemainingHealth()

   * Towers remaining → getTowersRemaining()

   * Time bonus & No-damage bonus

* endGame() – Finalize and cache the score.

### 2. SessionLeaderboardService


A temporary in-memory leaderboard that saves ranking data to
temp/session_leaderboard.json and cleans up after program shutdown.

✳️ Key Features

* Automatically loads previous session data.

* Registers a JVM shutdown hook to delete temp files safely.

* Submits player scores via:
```java
submitScore(long score);
```
* Sorts leaderboard entries by descending score and reassigns ranks.

* Integrates with PlayerNameService to display player names.

* Logs full submission info:
```java
Score 2300 submitted for player Player-001 (rank 3)
```

### 3. GameSessionManager
Prevents duplicate submissions during one playthrough:
```java
sessionManager.submitScoreIfNotSubmitted(boolean isVictory);
```

* Marks session as submitted once a score is recorded.

* Ensures only one submission per game session.

### 4. Game Over / Victory: Key Implementation

Both end-game screens automatically trigger score submission and rely on GameSessionManager to prevent duplicate uploads.

✅ Trigger Submission on Screen Load
```java
@Override
public void create() {
  // ... setup UI or elements
  submitCurrentScore(/* isVictory= */ false); // For Game Over
}
```
Victory screen just passes true:
```java
submitCurrentScore(true);
```
Submission Logic (Duplicate Prevention + Score Upload)
```java
private void submitCurrentScore(boolean isVictory) {
  try {
    var sessionManager = ServiceLocator.getGameSessionManager();
    if (sessionManager == null) {
      logger.error("Game session manager not available");
      return;
    }

    // Prevent duplicate submission within the same session
    boolean submitted = sessionManager.submitScoreIfNotSubmitted(isVictory);
    if (submitted) {
      logger.info("Successfully submitted {} score to leaderboard",
          isVictory ? "victory" : "game over");
    } else {
      logger.info("Score already submitted for this session, skipping duplicate submission");
    }
  } catch (Exception e) {
    logger.error("Failed to submit {} score to leaderboard",
        isVictory ? "victory" : "game over", e);
  }
}
```
### 5.MainGameScreen

Handles service initialization:
```java
if (ServiceLocator.getLeaderboardService() == null) {
    ServiceLocator.registerLeaderboardService(
        new SessionLeaderboardService("player-001"));
}
```

## Summary

This Point System module forms the foundation of all game scoring and leaderboard interactions.
It ensures:

* Accurate and fair score tracking.

* Automatic submission and ranking.

* Session-safe leaderboard management.

* Clean, testable architecture ready for backend or UI expansion.