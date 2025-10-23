#  Achievement System - Test Plan


## 1. Objectives
Verify the core achievement system:
- Achievement button & dialog
- Achievement unlock logic
- Achievement status display in Ranking
- Visual feedback (gray/golden)
- Persistence during game session

---
### 1.2 Test Scope

**In Scope**:
- ✅ Main menu Achievement button
- ✅ Achievement details dialog
- ✅ Achievement condition display
- ✅ Ranking interface achievement icons
- ✅ Automatic unlock logic
- ✅ Achievement state persistence
- ✅ Visual state transitions

## 2. Test Types
| Type | Purpose |
|------|----------|
| Unit | Verify AchievementService logic and VictoryScreen structure |
| Integration | Ensure unlock logic works with UI and leaderboard linkage |
| Manual | Visual & user interaction tests (Achievement dialog, Ranking popup) |


---

## 3. Key Test Scenarios

### 3. Key Test Scenarios

| ID | Scenario | Expected Result |
|----|-----------|----------------|
| 1 | First game victory | Participation, Perfect Clear, Tough Survivor unlocked |
| 2 | Defeat 5+ enemies | + Speed Runner unlocked |
| 3 | Defeat 20+ enemies | All 5 unlocked |
| 4 | Return to main menu | Unlock states persist |
| 5 | Click Achievement / Ranking | Dialog & icons display correctly |
| 6 | VictoryScreen loads AchievementService without crash | Class initializes successfully and AchievementService mock registered (no NullPointerException) |
| 7 | VictoryScreen implements Screen interface correctly | Reflection test passes; class is public, not abstract or interface |
| 8 | VictoryScreen field and constructor integrity | Reflection tests confirm fields and constructors exist ( ≥ 1 each ) |
| 9 | VictoryScreen dispose / show safety | Lifecycle methods (show/hide/dispose) execute without exceptions |
| 10 | Achievement-Leaderboard integration via VictoryScreen | Score submission on creation/show verified through mock session manager |

✅ All tests **PASSED (100%)**

***


## 4.Visual Eviden
### 1.achievements book
<img width="700" height="500" alt="b49eac1fd3eec10907461a723be23211" src="https://github.com/user-attachments/assets/6fe587b9-08dd-408e-b2ba-7a081f2d4a29" />

### 2.achievements
<img width="700" height="500" alt="dab6633e932941e4a8c3988fafd81326" src="https://github.com/user-attachments/assets/d55c0e33-5edf-4d9f-9f2c-34bd2688aa66" />

---

## 5. Summary
All achievement-related features function correctly across gameplay and UI.  
The system is stable, visually clear, and ready for integration into the final game build.
Additional unit tests for VictoryScreen were added to ensure structural integrity and proper AchievementService registration.


---

🎥 **Demo Video**:  
*A short in-game clip showing the Achievement System in action (see below).*


https://github.com/user-attachments/assets/b38a3a22-b145-4063-8573-737b18be5d53


