## Feature Overview

The Player Name Input System allows players to enter their custom name when starting a new game. This personalized name is displayed throughout the game interface and used in the ranking/leaderboard system, enhancing the player's gaming experience.

## Implementation

Core Components
1. PlayerNameService
Purpose: Centralized service for managing player names throughout the game session.
Key Features:
- Stores current player name
- Provides validation and sanitization
- Supports default fallback ("Player")
- Integrates with ServiceLocator pattern

2. PlayerNameInputDialog
Purpose: Custom dialog UI component for name input with validation.
Key Features:
- Modern UI design using SimpleUI styling system
- Real-time input validation (1-20 characters)
- Keyboard support (Enter to confirm, ESC to cancel)
- Error feedback with visual indicators
- Callback-based result handling

UI Elements:
- Title: "Enter Your Name"
- Text field with placeholder: "Your name here..."
- Validation hint: "Name must be 1-20 characters long"
- Buttons: "Start Game" and "Cancel"

3. MainMenuActions Integration
Purpose: Integrates name input flow into the main menu workflow.

Supporting Infrastructure
ServiceLocator Integration
- `ServiceLocator.registerPlayerNameService()` - Register service instance
- `ServiceLocator.getPlayerNameService()` - Access service globally
- Service persists across screen transitions via GdxGame storage

UI Display Integration
PlayerStatsDisplay (`com.csse3200.game.components.player.PlayerStatsDisplay`):
- Displays player name in top-left corner of game screen
- Updates automatically when name changes
- Uses ServiceLocator to access current name

Design Decisions
Why TextField + Dialog Approach?
- User Experience: Clean, focused input experience
- Validation: Real-time feedback prevents invalid inputs
- Consistency: Matches existing UI design patterns
- Accessibility: Keyboard navigation support

Input Validation Rules
- Length Limit: 1-20 characters to prevent UI overflow
- Required Field: Empty names default to "Player"
- Trimming: Automatic whitespace removal
- Character Support: Supports both English and Chinese characters

Service Architecture
- Centralized Management: Single source of truth for player name
- Global Access: Available throughout game via ServiceLocator
- Persistence: Maintained across screen transitions
- Default Handling: Graceful fallback to "Player" if no custom name

Future Improvements
Potential Enhancements
- Save Integration: Persist player names across game sessions
- Duplicate Prevention: Check for existing names in leaderboard
- Profile System: Link names to player profiles/achievements
- Customization: Allow name color/style customization
- Social Features**: Friend system based on player names

Technical Considerations
- Internationalization: Support for multiple languages
- Input Sanitization: Enhanced security for special characters
- Offline Mode: Local storage for names when offline
- Performance: Optimize name lookups in large leaderboards

Links and References
### Related Components
- RankingDialog: Displays player names in leaderboard format
- LeaderboardService: Manages scoring and ranking data
- PlayerRankingComponent: Tracks player performance metrics
- SimpleUI: Provides consistent styling system

Code Files Modified
- `MainMenuActions.java` - Main menu integration
- `PlayerStatsDisplay.java` - In-game name display
- `GdxGame.java` - Service initialization and persistence
- `ServiceLocator.java` - Service registration

New Files Created
- `PlayerNameService.java` - Core service implementation
- `PlayerNameInputDialog.java` - UI dialog component

Technical Specifications
Dependencies
- LibGDX Scene2D: UI framework for dialog and input components
- ServiceLocator Pattern: For global service access
- SimpleUI System: Custom styling framework

Performance Characteristics
- Memory Usage: Minimal (single string storage)
- UI Responsiveness: Immediate validation feedback
- Service Overhead: Negligible (simple getter/setter operations)

Browser/Platform Compatibility
- Desktop: Full keyboard support with Enter/ESC shortcuts
- Mobile: Touch-friendly input field (if implemented)
- Web: Compatible with HTML5 builds

