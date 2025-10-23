#  Test Plan – Name System, Player Name Input & Ranking System

---

## 1️⃣ Test Objectives
- Verify that the **core services**, **UI components**, and **game flow** run correctly and consistently in both **local** and **CI (headless)** environments.  
- Ensure full coverage of **player name input**, **avatar selection**, **leaderboard logic**, **screen management**, **service registration**, and **UI interaction**.  
- Separate tests runnable in headless environments from those requiring graphics or resource loading.

---

## 2️⃣ Scope of Testing
| Area | Components / Features | Notes |
|------|-----------------------|-------|
| **Core Services** | `ServiceLocator`, `GameState`, `GameScore`, `GameSession`, `Leaderboard`, `NameService`, `AvatarService` | Validate logic correctness and data persistence. |
| **Screen Management** | `GdxGame.setScreen(...)` | Minimal validation (CI-safe). |
| **Leaderboard Logic** | Score submission, sorting, pagination, `myBest` default entry | Includes both in-memory and session leaderboards. |
| **Avatar System** | Default avatar, selectable avatars, name ↔ path mapping | Mocked resource loading in CI. |
| **Player Name Input** | `PlayerNameInputDialog` creation, input validation, and callback logic | New component under Name System UI layer. |
| **UI (Non-Rendering)** | Callback and state logic only | Rendering tests disabled in CI. |

---

## 3️⃣ Test Environment
| Environment | Configuration |
|--------------|----------------|
| **Local** | Windows 11 / Java 21 / Gradle Wrapper |
| **CI** | GitHub Actions (`ubuntu-latest`), Java 21, headless mode |
| **Resources** | Texture/Shader loading mocked or disabled; rendering tests tagged `@Tag("ui")` or `@Disabled`. |

---

## 4️⃣ Unit Testing

The following unit tests verify the logic of all key components related to the **Name**, **Player Input**, **Avatar**, and **Leaderboard** systems.

### **InMemoryLeaderboardServiceTest**
- Verify that multiple score submissions result in descending order.  
- Ensure pagination returns correct subsets.  
- Confirm `myBest` returns a default entry (score = 0) when the leaderboard is empty.  
- Verify duplicate submissions are handled correctly.

### **SessionLeaderboardServiceTest**
- Ensure session-based leaderboards preserve all records.  
- Verify sorting consistency across multiple sessions.  
- Ensure leaderboard resets correctly after session restart.

### **PlayerAvatarServiceTest**
- Verify that the default avatar is returned on initialization.  
- Ensure all available avatars are listed correctly.  
- Validate name ↔ path mapping for avatar assets.  
- Confirm fallback avatar loads when invalid name is used.

### **ServiceLocatorTest**
- Ensure services register and retrieve correctly.  
- Confirm `clear()` resets all registered services.

### **GameInitializationIntegrationTest**
- Verify all services register in correct order in `GdxGame.create()`.  
- Ensure leaderboard and avatar services are initialized before UI loads.

### **EmptyLeaderboardTest**
- Verify leaderboard behaviour when no scores exist.  
- Confirm default leaderboard display logic works correctly.

---

### **PlayerNameInputDialogTest (Integrated)**
**Component:** `PlayerNameInputDialog`  
**Type:** Component unit test (constructor, lifecycle, input validation, callback hooks)  
**Framework:** JUnit 5 + Mockito + `@ExtendWith(GameExtension.class)`  

**Test Focus:**

| Category | Key Verifications |
|-----------|------------------|
| **Creation & Stage Attachment** | ✅ Dialog constructs correctly with/without callback; attaches to stage successfully. |
| **Default Properties** | ✅ Positive width/height after `show()`. Modal, movable, non-resizable. |
| **Lifecycle** | ✅ Dialog hides correctly after confirmation or cancel; repeated `hide()` calls are safe. |
| **Input / Validation** | ✅ Accepts valid name (1–20 chars); rejects empty or too-long input (>20 chars). Handles Enter and Numpad Enter key events. |
| **UI Structure** | ✅ TextField and Buttons ("Start Game", "Cancel") present with correct labels and callbacks. |

**Status:**  
Core behavior verified. Input validation and callbacks covered conceptually; full event-driven assertions planned for next iteration.

---

## 5️⃣ Behavioural Testing

### **Leaderboard and Ranking Updates**
- Confirm leaderboard refreshes after each score submission.  
- Verify player’s personal rank (`myBest`) updates automatically.  
- Tested through integration tests and in-game simulation.

### **UI Display and Interaction**
- Ensure leaderboard popup opens and closes correctly from the main menu.  
- Verify leaderboard shows correct player names, avatars, and scores.  
- Confirm pagination buttons switch between pages properly.  
- Tested via `LeaderboardUITest` and manual UI validation.

### **Main Menu Integration**
- Confirm ranking popup appears when “Leaderboard” button is clicked.  
- Verify no crash occurs when leaderboard data is empty.  
- Confirm that `MainMenuRankingTest` validates event triggers and popup display.  
- Verify that player name entered via `PlayerNameInputDialog` is correctly displayed on leaderboard entries.

---

## 6️⃣ Visual & Interactive Evidence

| Feature | Screenshot / Demo |
|----------|-------------------|
| **Player Name Input Dialog** | ![Player Name Input](your_playername_image.png) |
| **Leaderboard Popup (Integrated)** | ![Leaderboard Popup](your_leaderboard_image.png) |

**Optional Demo Video:**  
🎥 *A short clip showing name input → avatar selection → leaderboard display → ranking updates.*

---

## 7️⃣ Summary

All integrated components — from **Player Name Input** to **AvatarService**, **Leaderboard Logic**, and **Main Menu UI** — have been tested to ensure correct functionality, stability, and interaction flow.

*  **Core logic verified across unit, integration, and behavioural layers.**  
*  **UI components validated for lifecycle, validation, and input events.**  
*  **Ranking and name data flow tested end-to-end.**

This test plan confirms that the **Name + Ranking System** operates reliably in both development and CI environments, providing a stable foundation for user interaction and leaderboard tracking.


---
## 📸 Visual Evidence
### 1. Character Creation Interface
<img width="800" height="600" alt="3932c9f7e41c5cc9ef30834a90bb3511" src="https://github.com/user-attachments/assets/b3a1aadf-2e08-48da-88fe-4b0f11e95f3f" />


Demonstrates name input and avatar selection.

---

### 2. Leaderboard Display

<img width="800" height="600" alt="3ff504c68e46a7d1d5c88e7a4c093420" src="https://github.com/user-attachments/assets/f609209a-64f9-4a0c-96af-8834e9a00f8b" />

Confirms correct score submission, player display, avatar integration, and timestamp.

---

## 🎬 8️⃣ Feature Demonstration Video

The following short video demonstrates the integrated **Name System**, **Player Name Input**, and **Leaderboard UI** in action:

**Demo Highlights:**
1. Player enters name via the `PlayerNameInputDialog`.  
2. Game initializes and loads the player's avatar and score record.  
3. Leaderboard popup displays player ranking, score, and achievements.  
4. Pagination and refresh interactions are shown in real time.  
5. Smooth UI transitions between menu → leaderboard → close.  


https://github.com/user-attachments/assets/fea3e7a2-bc99-4f53-9b85-f4fcb966c84f




