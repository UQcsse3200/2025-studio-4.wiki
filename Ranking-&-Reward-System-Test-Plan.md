# Ranking & Reward System Test Plan

## Scope
This test plan covers the core ranking and reward system implemented in Sprint 1.  
The following components are tested:
- Reward
- RewardGenerator
- LeaderboardEntry
- InMemoryLeaderboardService

UI-related components such as LeaderboardUI, LeaderboardPopup, and MinimalSkinFactory are not unit tested. They will be verified manually during gameplay.

## Test Types
- **Unit Tests**: Implemented with JUnit 5 and Mockito, run via Gradle (`./gradlew test`).  
- **Manual Tests**: For UI classes (LeaderboardUI, LeaderboardPopup, Controller), verified by observing correct rendering, interactions, and updates during gameplay.

## Tools
- JUnit 5  
- Mockito (for mocking PlayerRankingComponent)  
- Gradle test runner  
- IntelliJ IDEA (for local development and execution)

## Responsibilities
- Automated tests and modifications implemented by **Ziqin Sun**.  
- Manual testing of UI elements shared among team members.  

## Acceptance Criteria
- All unit tests pass (green checks in CI).  
- Rewards are generated correctly for each condition:
  - Slayer (>=10 kills)  
  - Perfect Clear (no damage)  
  - Tough Survivor (high HP)  
  - Speed Runner (time under 60s)  
  - Participation (fallback reward)  
- Leaderboard services can:
  - Accept submitted scores  
  - Retrieve stored entries  
  - Return current player’s best result  
- UI elements display and interact correctly during gameplay (verified manually).  
