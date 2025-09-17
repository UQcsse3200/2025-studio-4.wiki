## Opening Cutscene

The **Opening Cutscene** is the first screen players encounter when launching the game, serving as an immersive introduction to the Box Forest Defense universe. It establishes the game's atmosphere, narrative context, and provides essential gameplay instructions through a carefully choreographed visual sequence.

### Cutscene Creation & Role

* Replaces the traditional loading screen with a cinematic introduction.
* Positioned as the entry point of the game experience, automatically launched on startup.
* Acts as the narrative foundation: introduces the game world, story context, and basic controls.
* Uses Opening_Cutscene_Screen.png as primary background with multiple fallback options.

**Visual Sequence & Animation**
* **Logo Introduction:** Game logo fades in over 1 second, displayed for 3 seconds total.
* **Title Presentation:** "Box Forest Defense" title and subtitle fade in with 1-second transition.
* **Story Narration:** Immersive story text appears with 1.5-second fade, explaining the mystical Box Forest setting.
* **Instruction Display:** Gameplay instructions and controls fade in over 1 second.
* **Version Information:** Technical details appear alongside instructions.
* **Automatic Transition:** Complete sequence lasts 12 seconds before transitioning to main menu.

**Background Customization**
* **Multiple Background Options:** Six different background images available for variety.
* **Dynamic Selection:** Background can be changed programmatically via withBackground() method.
* **Fallback System:** Defaults to Opening_Cutscene_Screen.png if invalid index provided.
* **Asset Management:** All backgrounds preloaded through ResourceService for smooth transitions.

**↓↓  Here’s a live demo  ↓↓**

https://github.com/user-attachments/assets/09ac0f49-f4e9-409f-85f9-097892031991




### Usage Guidelines

**For Developers**

1. Initialize Opening Cutscene in GdxGame.create() or manually set with:

   ```java
   game.setScreen(GdxGame.ScreenType.OPENING_CUTSCENE);
   // Or with custom background:
   game.setOpeningCutsceneWithBackground(backgroundIndex);
   ```
2. Preload required assets in ResourceService:
* images/Opening_Cutscene_Screen.png (primary background)
* images/logo.png (game logo)
* Additional background options as needed
3. Customize timing constants for different animation phases:
* totalDuration = 12f (total cutscene length)
* logoDuration = 3f (logo display time)
* titleDuration = 2f (title display time)
* storyDuration = 4f (story text display time)
4. Clean up resources in dispose() method to prevent memory leaks.

**For Players**

* Experience the immersive introduction to understand the game world and story.
* Read the story text to learn about the mystical Box Forest setting.
* Pay attention to control instructions for optimal gameplay experience.
* The cutscene automatically transitions to the main menu after completion.

# UML Diagram
![Opening Cutscene](https://github.com/user-attachments/assets/48aca8dc-4cfa-4310-9b40-124a5fbca227)
