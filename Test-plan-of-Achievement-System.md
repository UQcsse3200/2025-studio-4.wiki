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
| Unit | Verify AchievementService logic |
| Integration | Ensure unlock logic works with UI |
| Manual | Visual & user interaction tests |

---

## 3. Key Test Scenarios

| ID | Scenario | Expected Result |
|----|-----------|----------------|
| 1 | First game victory | Participation, Perfect Clear, Tough Survivor unlocked |
| 2 | Defeat 5+ enemies | + Speed Runner unlocked |
| 3 | Defeat 20+ enemies | All 5 unlocked |
| 4 | Return to main menu | Unlock states persist |
| 5 | Click Achievement / Ranking | Dialog & icons display correctly |

All tests ✅ **PASSED (100%)**

---

## 4. Known Limitations
- Achievements not saved after closing game  
- No unlock notification animation  
- No reward system yet  

---

## 5. Summary
All achievement-related features function correctly across gameplay and UI.  
The system is stable, visually clear, and ready for integration into the final game build.

---

🎥 **Demo Video**:  
*A short in-game clip showing the Achievement System in action (see below).*

https://github.com/user-attachments/assets/927e89ec-54b3-4bfb-b207-bd856cd78275

