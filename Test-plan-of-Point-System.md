#  Test Plan – Point System

---

## 1️⃣ Test Objectives

- Verify that the **Point System** correctly tracks, calculates, and stores player performance data.  
- Ensure proper integration between **GameScoreService**, **Player Components**, **GameSessionManager**, and **LeaderboardService**.  
- Validate that the system handles both **real-time score updates** and **final score calculations** after each match (Victory or Game Over).  
- Confirm prevention of **duplicate leaderboard submissions** and persistence of data within the same session.  

---

## 2️⃣ Scope of Testing

| Area | Components / Features | Notes |
|------|-----------------------|-------|
| **Core Calculation** | `GameScoreService`, `PlayerScoreComponent`, `PlayerRankingComponent` | Verify correct computation of base and bonus scores (kills, towers, health). |
| **Session Handling** | `GameSessionManager` | Validate session-based score lifecycle (new game, victory, game over). |
| **Leaderboard Submission** | Integration with `LeaderboardService` | Ensure score uploads once per session; test duplicate prevention logic. |
| **Service Management** | `ServiceLocator`, `EntityService` | Confirm correct registration and availability of all services. |
| **UI Trigger** | Victory / GameOver screen calling `submitCurrentScore(boolean isVictory)` | Check correct UI trigger and no redundant submissions. |
| **Persistence** | Cross-match score retention | Ensure leaderboard state persists until session reset. |

---

## 3️⃣ Test Environment

| Environment | Configuration |
|--------------|----------------|
| **Local** | Windows 11 / Java 21 / Gradle Wrapper |
| **CI (Headless)** | GitHub Actions (`ubuntu-latest`), headless LibGDX mode |
| **Resources** | Texture/Shader loading mocked; rendering tests disabled in CI |
| **Frameworks** | JUnit 5, Mockito, `@ExtendWith(GameExtension.class)` |

---

## 4️⃣ Unit Testing

### **GameScoreServiceIntegrationTest**
- Validates core score calculation and integration with player components.  
- Confirms correct computation of base score (from kills) and bonus score (from health and towers).  
- Ensures final score is non-negative and reflects session stats.  

### **PlayerScoreComponentTest**
- Tests score accumulation through `addPoints()` and `getScore()`.  
- Confirms reset behavior at the start of a new game.  

### **PlayerRankingComponentTest**
- Validates tracking of kills, remaining health, and towers.  
- Confirms proper data flow to `GameScoreService`.

### **GameSessionManagerTest**
- Ensures score lifecycle resets correctly at session restart.  
- Tests internal state changes when calling `submitScoreIfNotSubmitted()`.

### **ServiceLocatorTest**
- Confirms successful registration and retrieval of `GameScoreService` and `EntityService`.  
- Verifies `clear()` removes all registered services cleanly.

---

## 5️⃣ Behavioural Testing

### **Score Calculation Flow**
- Simulate a full match:
  1. Player defeats multiple enemies → adds points.  
  2. Health and tower status recorded.  
  3. Final score calculated on victory.  
- Validate total score = base + bonuses.  
- Confirm the printed log output matches expected breakdown (e.g., “Base score: 550”, “Expected bonus: 530”).

### **Duplicate Submission Prevention**
- Test `submitCurrentScore(true)` multiple times within one session.  
- Expect only one successful submission; others should log `"skipping duplicate submission"`.  

### **Leaderboard Update**
- Validate automatic upload to leaderboard after victory.  
- Confirm data consistency between local player score and leaderboard entry.  

### **Game Over Condition**
- Simulate `submitCurrentScore(false)` after losing.  
- Verify no crash occurs and leaderboard entry still created with correct score.  

### **Persistence Check**
- Play multiple matches within one session.  
- Ensure leaderboard retains history and does not overwrite previous entries until session reset.

---

## 6️⃣ Integration Testing

### **End-to-End Flow**
- **From Player Action → Leaderboard Display**
  1. Player kills enemies → score increases.  
  2. Victory triggers `submitCurrentScore(true)`.  
  3. `GameSessionManager` submits score if not already done.  
  4. Leaderboard updates via `LeaderboardService`.  
  5. Player sees final score in UI popup.  

- Ensure no service dependency errors during this full pipeline.

### **UI Integration**
- Trigger `submitCurrentScore()` from both Victory and Game Over screens.  
- Verify correct log output and single upload event per session.

---

## 7️⃣ Summary

*  **Core logic verified:** Calculation, session management, and leaderboard submission all tested.  
*  **Component integration ensured:** `GameScoreService` communicates correctly with player and leaderboard modules.  
*  **Duplicate prevention validated:** Score only uploads once per session.  
*  **Data persistence confirmed:** Leaderboard state preserved during playthrough.  

The Point System has been validated as a **stable, end-to-end scoring framework** for the Tower Defense gameplay loop.

---

## 8. Feature Demonstration Video
### Video Overview

This short demo illustrates the Point System and Leaderboard integration in two game outcomes:

Defeat Case – player loses the game; leaderboard correctly displays 0 score.

Victory Case – player wins; leaderboard displays the calculated final score.

Note: The current build does not yet include real-time in-game score display, but final scores are accurately shown upon game completion.

▶ Watch the Demos

1️⃣ Defeat – Score = 0

Demonstrates the leaderboard submission logic when the player fails the round.


https://github.com/user-attachments/assets/de97d8b5-408c-484c-945a-00bdff8ff27e


2️⃣ Victory – Score Calculation and Submission

Shows successful score calculation and leaderboard update after winning the game.


https://github.com/user-attachments/assets/aa669e34-f601-42e7-ac3a-f2e5a023ecca



---

