# Pause Menu

## Overview
The **Pause Menu** overlays the game with a dim and shows a centered menu. It includes **Resume** and **Settings** (opens Settings as an overlay without leaving gameplay). Optionally, add **Quit to Main Menu** if desired.

## Controls
- **ESC / P:** Toggle Pause
- **Pause Button (UI):** Top-left icon toggles Pause
- **Resume:** Unpauses the game
- **Settings:** Hides Pause UI and opens the Settings overlay (game remains paused)

## Flow
1. **Pause:** set `timeScale = 0` and trigger `"showPauseUI"`.
2. **Settings from Pause:** `"hidePauseUI"` → `"showSettingsOverlay"`.
3. **Back from Settings:** `"hideSettingsOverlay"` → `"showPauseUI"`.
4. **Resume:** set `timeScale = 1` and trigger `"hidePauseUI"`.

## Architecture
- **Components**
  - `PauseInputComponent` — handles **ESC/P** and emits `"togglePause"`.
  - `PauseMenuDisplay` — builds the pause overlay and wires button actions.
  - Game actions/controller (e.g., `MainGameActions`) — applies time scaling and shows/hides UIs.
- **Events**
  - **From input:** `"togglePause"`
  - **Handled by actions/controller:**
    - `"pause"` → `timeScale = 0`, `"showPauseUI"`
    - `"resume"` → `timeScale = 1`, `"hidePauseUI"`
  - **From `PauseMenuDisplay`:**
    - **Resume** → `"resume"`
    - **Settings** → `"hidePauseUI"` then `"showSettingsOverlay"`

## Typical Wiring (Example)
```java
// Input toggles pause
entity.getEvents().addListener("togglePause", this::onTogglePause);
private boolean isPaused = false;

private void onTogglePause() {
  if (!isPaused) {
    isPaused = true;
    ServiceLocator.getTimeSource().setTimeScale(0f);
    entity.getEvents().trigger("showPauseUI");
  } else {
    isPaused = false;
    ServiceLocator.getTimeSource().setTimeScale(1f);
    entity.getEvents().trigger("hidePauseUI");
  }
}

// Pause -> Settings (button in PauseMenuDisplay)
entity.getEvents().trigger("hidePauseUI");
entity.getEvents().trigger("showSettingsOverlay");

## Assets

Pause Button: top-left icon (project asset)

Dim: the Settings overlay’s dim is generated at runtime (no external image needed)

Skin: buttons/labels use the project skin; panels prefer window/dialog

## Troubleshooting

ESC resumes but Settings stays up: Ensure ESC in the settings overlay triggers "hideSettingsOverlay" first (the settings overlay consumes ESC/P and returns to Pause).

Overlay ordering: If any HUD draws above Settings, push the overlay Stack to front or hide that HUD while Settings is open.