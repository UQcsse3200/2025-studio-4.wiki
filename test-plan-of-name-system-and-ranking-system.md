## 1️⃣ Test Objectives
- Verify that the core services and game flow run correctly and consistently in both **local** and **CI (headless)** environments.  
- Ensure coverage of **avatar selection**, **leaderboard**, **screen management**, **service registration**, and **basic UI logic**.  
- Separate tests runnable in headless environments from those requiring graphics or resource loading.  

---

## 2️⃣ Scope of Testing
| Area | Components / Features | Notes |
|------|-----------------------|-------|
| **Core Services** | `ServiceLocator`, `GameState`, `GameScore`, `GameSession`, `Leaderboard`, `NameService`, `AvatarService` | Validate logic correctness and data persistence. |
| **Screen Management** | `GdxGame.setScreen(...)` | Minimal validation (CI-safe). |
| **Leaderboard Logic** | Score submission, sorting, pagination, `myBest` default entry | Includes both in-memory and session leaderboards. |
| **Avatar System** | Default avatar, selectable avatars, name ↔ path mapping | Mocked resource loading in CI. |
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

The following unit tests verify the logic of all key components related to the Ranking and Leaderboard system.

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

---
## 📸 Visual Evidence
### 1. Character Creation Interface
<img width="468" height="671" alt="59ad2d4022b53918b94de6059464ce77" src="https://github.com/user-attachments/assets/05a41a0c-bc34-4064-8ec5-29b767cd299a" />

Demonstrates name input and avatar selection.

---

### 2. Leaderboard Display
<img width="750" height="582" alt="d3b0f645513f62939a138825d76d3ed3" src="https://github.com/user-attachments/assets/a8066ab3-e2d6-4679-9070-e8132432869e" />

Confirms correct score submission, player display, avatar integration, and timestamp.

---

