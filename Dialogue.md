# Dialogue System

## Overview
- The intro dialogue feature is driven by `IntroDialogueComponent`, a Scene2D UI overlay that pauses gameplay, walks through scripted lines, and resumes the game via a completion callback (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:37`).
- Dialogue content is described with `DialogueEntry` records and grouped per map in `DialogueConfig`, allowing dynamic substitution of the player’s name and avatar through `ServiceLocator`-backed services (`source/core/src/main/com/csse3200/game/components/maingame/DialogueConfig.java:10`).
- `DialogueAudioManager` centralises audio preloading and playback so each line can ship with narration or effects and respect the player’s sound settings (`source/core/src/main/com/csse3200/game/components/maingame/DialogueAudioManager.java:19`).

## Runtime Lifecycle
1. A game area (e.g., `ForestGameArea` or `ForestGameArea2`) instantiates a lightweight entity with `IntroDialogueComponent`, supplying a script and an `onComplete` action to unlock gameplay features afterward (`source/core/src/main/com/csse3200/game/areas/ForestGameArea.java:1097`, `source/core/src/main/com/csse3200/game/areas2/MapTwo/ForestGameArea2.java:1013`).
2. During `create()`, the component preloads textures, freezes the global time source, builds the overlay, and enters the first line (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:74`).
3. Each click on the overlay or "continue" button advances the script. Audio cues are stopped and restarted per line to avoid overlap (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:269`).
4. When the script ends or the player presses "skip", `finishDialogue()` tears down the overlay, releases resources, restores the original time scale, and runs the completion callback before disposing the hosting entity (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:401`).

## Dialogue Data Model
- `DialogueEntry` records capture six optional fields: text, portrait path, sound path, portrait side, dialogue background, and speaker name. Several convenience constructors preserve backwards compatibility for scripts that only set the first few fields (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:538`).
- `DialogueConfig` offers map-specific factory methods (`getMap1Dialogue`, `getMap2Dialogue`) that assemble ordered `DialogueEntry` lists. These builders consult `PlayerNameService` and `PlayerAvatarService` when available so the dialogue reflects player customization (`source/core/src/main/com/csse3200/game/components/maingame/DialogueConfig.java:47`, `source/core/src/main/com/csse3200/game/components/maingame/DialogueConfig.java:91`).
- Scripts can mix narrator and player lines by switching `portraitSide` (`"left"`/`"right"`), specifying backgrounds (`talker.png`, `talker2.png`), and naming speakers. Missing assets are tolerated with graceful fallbacks and logging.

## UI Composition
- `buildOverlay()` assembles a semi-transparent full-screen table, a dialog card, portrait image, speaker name plaque, and dedicated continue/skip buttons using Scene2D widgets (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:116`).
- Button skins pull from `UIStyleHelper`’s `continueButtonStyle()` and `skipButtonStyle()`, which in turn load nine-patch textures (`images/continue.png`, `images/skip.png`) and resolution-aware fonts (`source/core/src/main/com/csse3200/game/ui/UIStyleHelper.java:54`, `source/core/src/main/com/csse3200/game/ui/UIStyleHelper.java:82`).
- `advanceDialogue()` dynamically positions the portrait beside the dialog card, reflows the speaker name container, sets per-line backgrounds while preserving aspect ratios for “talker” frames, and wraps text with a custom bitmap font sized for the current resolution.

## Audio Handling
- `preloadSounds()` batches unique `soundPath` values from the script and ensures they are loaded via `ResourceService` before playback begins; this avoids hitches partway through the dialogue (`source/core/src/main/com/csse3200/game/components/maingame/DialogueAudioManager.java:32`).
- `playSound()` respects the user’s master sound volume and multiplies it with an adjustable dialogue gain so voice lines can be pushed slightly above ambient effects (`source/core/src/main/com/csse3200/game/components/maingame/DialogueAudioManager.java:72`).
- Utility methods allow pausing, resuming, and overriding the multiplier at runtime (`source/core/src/main/com/csse3200/game/components/maingame/DialogueAudioManager.java:160`, `source/core/src/main/com/csse3200/game/components/maingame/DialogueAudioManager.java:200`).

## Integration with Game Areas
- `ForestGameArea` gates tower UI, music, and wave spawning until the dialogue’s completion callback fires, ensuring the player is briefed before combat begins (`source/core/src/main/com/csse3200/game/areas/ForestGameArea.java:1097`).
- `ForestGameArea2` uses the same pattern but additionally spawns the hero placement UI only after dialogue completion so the tutorial flow remains controlled (`source/core/src/main/com/csse3200/game/areas2/MapTwo/ForestGameArea2.java:1013`).
- Both areas rely on `spawnEntity` to add the dialogue component to the active stage, so no special rendering code is required elsewhere.

## Gameplay Flow Safeguards
- Time is paused by setting the global `TimeSource` scale to 0 during dialogue and restored afterward to preserve deterministic wave timing (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:110`, `source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:421`).
- `CameraZoomDragComponent` suppresses camera scrolling while any entity hosts `IntroDialogueComponent`, preventing the player from moving the view beneath the modal overlay (`source/core/src/main/com/csse3200/game/components/CameraZoomDragComponent.java:110`, `source/core/src/main/com/csse3200/game/components/CameraZoomDragComponent.java:217`).
- The component consumes input via an `InputListener` so clicks outside the buttons still advance the dialogue but do not leak to the underlying world (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:142`).

## Asset & Styling Dependencies
- Portraits, backgrounds, and fonts are lazily requested via `ResourceService`. Ensure new assets are preloaded either in the area’s `loadAssets()` or by extending `preloadPortraits()` with additional paths (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:89`).
- Dialogue cards default to a rounded parchment-style background supplied by `SimpleUI`, but per-line backgrounds can leverage custom art to match speakers or locations (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:306`).
- Buttons and fonts expect the `flat-earth/skin/fonts` assets to be available; missing fonts fall back to `SimpleUI.font()` to keep the dialogue legible.

## Extending the System
1. Define a new script builder in `DialogueConfig` or load an external JSON and convert it to `DialogueEntry` objects.
2. Ensure required textures and sounds are either preloaded by `ResourceService` or listed for lazy loading prior to spawning the dialogue.
3. Spawn `IntroDialogueComponent` with the script and a completion callback that unblocks the next piece of gameplay (UI, waves, tutorial prompts, etc.).
4. Optionally adjust `DialogueAudioManager.setVolumeMultiplier()` to balance narration against other effects during the new sequence.
5. If additional UI behaviour is needed (e.g., animated portraits), extend `IntroDialogueComponent` or subclass it and override `advanceDialogue()` while keeping the cleanup contract intact.

## Troubleshooting & Tips
- If portraits or backgrounds do not appear, confirm the asset paths are correct and preloaded—`resolveTexture` silently returns `null`, leaving the slot empty (`source/core/src/main/com/csse3200/game/components/maingame/IntroDialogueComponent.java:289`).
- Audio failing to play typically indicates the sound was not preloaded or the path is wrong; watch for logger warnings emitted inside `playSound()` (`source/core/src/main/com/csse3200/game/components/maingame/DialogueAudioManager.java:103`).
- Multiple simultaneous dialogues are not supported; any second instantiation will keep camera input locked until all active components complete. Dispose or finish the first dialogue before spawning another.
- When scripting localisation-ready text, keep the UI card width/height ratios in mind—long strings may require manual line breaks or future font scaling adjustments.

