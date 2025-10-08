# Point System & Leaderboard Integration

##  Overview

This module documents the **integration layer** between the game’s core **Point System** (developed by another team) and our team’s **Leaderboard UI System**. 
While the core calculation logic (score, bonuses, kill tracking, etc.) is handled by the **GameScoreService**, 
our responsibility focuses on how that computed score is **retrieved, displayed, and managed** within the **Leaderboard interface**.
---

###  Our Team’s Responsibilities

✅ Retrieve final score and player data from **GameSessionManager** and **GameScoreService**.  
✅ Submit the final score to the **LeaderboardService** once per session (Victory or Game Over).  
✅ Display the submitted score, player name, and timestamp in the **Leaderboard UI**.  
✅ Ensure the leaderboard view updates correctly and prevents duplicate submissions.  
✅ Integrate leaderboard popup with achievements and ranking display.

### 🎮 Example — In-Game Leaderboard Integration

Below is the in-game leaderboard interface showing the connection between the **Point System** and the **Leaderboard UI**.  
<img width="650" height="402" alt="微信图片_20251008172721_752_243" src="https://github.com/user-attachments/assets/1f5654f9-0800-4662-83bb-306a925a78ec" />

When a player finishes a match, the final score is calculated and automatically submitted to the leaderboard.


*Figure: The player's calculated score (3924) is displayed and synchronized with the leaderboard system.*

---

##  Architecture Overview

<img width="400" height="600" alt="微信图片_2025-10-08_184409_703" src="https://github.com/user-attachments/assets/9a5f06f6-fa41-4f66-a6ef-922b826e017e" />

## Core Components
### 1. GameSessionManager Integration

Receives the final score from the Point System and triggers leaderboard submission.
```java
var scoreService = ServiceLocator.getGameScoreService();
long finalScore = scoreService.calculateFinalScore(isVictory);
ServiceLocator.getLeaderboardService().submitScore(finalScore);
```
* Ensures one submission per session (submitScoreIfNotSubmitted).

* Logs successful submissions and handles default scores if the score service is unavailable.

### 2. Leaderboard UI Display (Team 7)

Our team designed and implemented the Leaderboard popup UI that:

* Displays player rank, name, score, and timestamp.

* Integrates with Achievements section below the leaderboard.

* Provides pagination (Prev / Next) and responsive scaling for different resolutions.


## 🧩 Collaboration Overview

While our team (Team 7 — **Ranking & Leaderboard System**) primarily focused on **score display and leaderboard UI**,  
successful integration required close collaboration with other development teams responsible for score calculation and session management.

This collaboration ensured that the **final score flow** — from in-game combat events to leaderboard display — was seamless and accurate.

---

## 🔗 Integration Workflow
After the enemy is killed, the Enemy Team triggers bonus points, which are calculated by the Point System and submitted by the Session Manager; Subsequently, the Leaderboard UI developed by our team displays the ranking results, and the Achievement System synchronously updates the achievement progress.
The overall data flow spans multiple team boundaries:

<img width="400" height="600" alt="f4fe70259a881308867b149bb8db1308" src="https://github.com/user-attachments/assets/68314127-5254-4870-9751-4ccbeff6feeb" />


## 🛠️ Collaboration Points

| Collaborating Point | Module / API Used | Integration Description |
|--------------------|------------------|--------------------------|
| **Point System** | `GameScoreService.calculateFinalScore()` | Retrieves computed score after game ends. Ensures accurate point calculation based on kills, health, towers, etc. |
| **Game Session** | `GameSessionManager.submitScoreIfNotSubmitted()` | Prevents duplicate score uploads per playthrough. Used to confirm valid score submission. |
| **Achievement System** | `AchievementService` (badge sync) | Displays earned achievements in the same popup below leaderboard. |
| **UI Framework Team** | `SimpleUI`, `DialogService` | Provides reusable UI window components for Leaderboard and Achievement display. |


💬 Team Communication Highlights

Throughout this sprint, our collaboration included:

Weekly syncs with Point System Team to confirm score data format and update timing.

Integration testing sessions to ensure leaderboard refresh after Game Over and Victory events.

Joint debugging of asynchronous score submissions between GameScoreService and LeaderboardService.

Shared documentation updates to align data models for player name, avatar, and score time format.

---
## Summary

This Point System module forms the foundation of all game scoring and leaderboard interactions.
It ensures:

* Accurate and fair score tracking.

* Automatic submission and ranking.

* Session-safe leaderboard management.

* Clean, testable architecture ready for backend or UI expansion.