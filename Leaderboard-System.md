# Leaderboard System

Class: `LeaderboardController`, `LeaderboardPopup`, `LeaderboardUI`

## Overview(v2.0)
The **Leaderboard System** provides a structured way to display player rankings after or during gameplay.  
It connects the game UI with backend ranking data and allows players to review their performance and compare scores with others.  
This system integrates seamlessly with the existing `ServiceLocator` architecture, ensuring easy access to the leaderboard service across game components.

<img width="700" height="400" alt="ede4c9a5effb2219cfef6cb43e242560" src="https://github.com/user-attachments/assets/b8520be8-2a31-4f46-b3fc-845126338d62" />


*Figure: The in-game leaderboard popup showing player ranking, score, time, and achievement icons.*

**Main Components**
- `LeaderboardController`: Handles pagination and data fetching from `LeaderboardService`.
- `LeaderboardPopup`: Displays the leaderboard in a modal dialog.
- `LeaderboardUI`: Provides the "Leaderboard" button in the main UI to open the popup.
- `MinimalSkinFactory`: Defines the minimal skin and color scheme for UI consistency.

**Core Features**
- Paginated leaderboard view  
- Responsive UI scaling  
- Integrated service registration and initialization  
- Simple navigation controls (`Prev`, `Next`, `Close`)  
- Game Pause & Resume

---

## Features Implemented

### 1. LeaderboardController
Handles data logic and communication with the `LeaderboardService`.

✳️**Responsibilities:**

* Loads leaderboard entries with pagination

* Tracks the current offset (pageSize = 20)

* Prevents going below the first page with Math.max(0, offset - pageSize)

```java
public class LeaderboardController {
    private final LeaderboardService service;
    private final int pageSize = 20;
    private int offset = 0;
    private boolean friendsOnly = false;

    public List<LeaderboardEntry> loadPage() {
        return service.getEntries(new LeaderboardQuery(offset, pageSize, friendsOnly));
    }

    public void nextPage() { offset += pageSize; }
    public void prevPage() { offset = Math.max(0, offset - pageSize); }
    public boolean isFirstPage() { return offset == 0; }

    public void toggleFriends() {
        friendsOnly = !friendsOnly;
        offset = 0;
    }
}
```
### 2. LeaderboardPopup

Responsible for the visual display of the leaderboard as a popup window.

✳️ **Layout & UI:**

* Displays header: Rank (#), Player, Score, Time

* Includes navigation buttons: < Prev and Next >

* Closes with the Close button
```java
public class LeaderboardPopup extends Dialog {
    public LeaderboardPopup(Skin skin, LeaderboardController controller) {
        super("Leaderboard", skin);
        setModal(true);
        setMovable(false);
        pad(16);
        getTitleLabel().setAlignment(Align.center);

        // Buttons
        friendsBtn = new TextButton("All", skin);
        closeBtn = new TextButton("Close", skin);
        prevBtn = new TextButton("< Prev", skin);
        nextBtn = new TextButton("Next >", skin);
    }
}
```
### 3.Popup Behavior – Game Pause & Resume

The **LeaderboardPopup** component also manages the game’s **pause and resume behavior** when the leaderboard window is opened or closed.

When the popup is displayed, the in-game time is paused to prevent ongoing gameplay updates (such as enemy movement, tower firing, or animations).  
Once the popup is dismissed, normal gameplay resumes.

#### Implementation Details
```java
@Override
public void showOn(Stage stage) {
    // Pause the game when leaderboard is shown
    ServiceLocator.getTimeSource().setTimeScale(0f);

    stage.addActor(this);
    pack();
    setPosition(
        Math.round((stage.getWidth() - getWidth()) / 2f),
        Math.round((stage.getHeight() - getHeight()) / 2f)
    );
}

public void dismiss() {
    // Resume the game when leaderboard is closed
    ServiceLocator.getTimeSource().setTimeScale(1f);

    addAction(Actions.sequence(
        Actions.parallel(
            Actions.alpha(0f, 0.12f),
            Actions.scaleTo(0.98f, 0.98f, 0.12f)
        ),
        Actions.removeActor()
    ));
}
```

### 4. LeaderboardUI

Handles integration with the game’s main interface.

✳️ Responsibilities:

* Creates and registers the Leaderboard button in the upper right corner

* Opens the popup dialog when clicked

* Ensures leaderboard service is available before initialization

```java
public class LeaderboardUI extends Component {
    public void create() {
        Stage stage = ServiceLocator.getRenderService().getStage();
        skin = MinimalSkinFactory.create();

        TextButton open = new TextButton("Leaderboard", skin);
        stage.addActor(open);

        open.addListener(e -> {
            var lb = ServiceLocator.getLeaderboardService();
            var controller = new LeaderboardController(lb);
            new LeaderboardPopup(skin, controller).showOn(stage);
            return true;
        });
    }
}
```

### 5. MinimalSkinFactory

Defines a minimal, reusable LibGDX skin.
```java
public final class MinimalSkinFactory {
    public static Skin create() {
        Skin skin = new Skin();
        skin.add("text", Color.WHITE);
        skin.add("bg", new Color(0x111111ff));
        skin.add("accent", new Color(0x3fa7ffff));
        // More color and font definitions...
        return skin;
    }
}
```

Provides consistent UI style for buttons, labels, and tables.


## Summary of Interaction Flow

1. LeaderboardUI adds a clickable “Leaderboard” button to the stage

2. Clicking it opens a LeaderboardPopup

3. Popup retrieves data from LeaderboardController

4. Controller fetches entries from LeaderboardService

5. Player can:

    * Navigate pages (Prev / Next)
 
    * Close the dialog

<img width="400" height="600" alt="e76918f966923b20e2d09fa8f109d978" src="https://github.com/user-attachments/assets/1b12ea3f-831e-4e13-9930-697af3e459d0" />

## 🎨 UI Style & Visual Update (v2)

### Overview
The **Leaderboard System (v2)** introduces a refreshed visual design to improve readability, cohesion, and immersion.  
This update aligns the leaderboard popup with the game’s medieval parchment theme, enhancing both visual aesthetics and user experience.

The redesign includes:
- A new **brown parchment background** with a crown emblem.
- Unified **Segoe UI font styles** for all text.
- Consistent **orange button styles** for a warm and cohesive interface.

---

### 🖼 Background Integration
The leaderboard popup now uses a **thematic parchment-style background** for improved atmosphere.

- Replaced old beige UI texture with `images/leaderboard background.png`.
- The new texture dynamically scales to fit different screen sizes.
- Added a fallback mechanism: if the texture fails to load, the popup retains a minimal neutral background.

```java
Texture bgTexture = ServiceLocator.getResourceService()
    .getAsset("images/leaderboard background.png", Texture.class);
TextureRegionDrawable drawable = new TextureRegionDrawable(new TextureRegion(bgTexture));
drawable.setMinWidth(0);
drawable.setMinHeight(0);
setBackground(drawable);
```

