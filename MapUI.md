

## MAPUI

**Combat UI Optimization:**
- Certain UI elements are automatically hidden during active combat
- This reduces visual clutter and improves gameplay focus
- Essential information (resources, tower selection) remains visible
- UI state is managed through the game state service
https://github.com/user-attachments/assets/c6ee71cc-9e9c-4e13-866f-25f9f97e5aba
--

https://github.com/user-attachments/assets/c6ee71cc-9e9c-4e13-866f-25f9f97e5aba

-

## Battle System

### Ready for Fight Animation System

When the game starts or between waves, an animated opening sequence plays to prepare players for combat.

#### Animation Sequence

The system displays three words in sequence: **"Ready"**, **"for"**, **"Fight!"**

**Technical Specifications:**
- **Font**: `arial_black_32.fnt` (fallback to default font if unavailable)
- **Color**: RGB(246, 255, 205) - Light yellow-green
- **Position**: Screen center
- **Initial Scale**: 3.0x

#### Animation Timeline (Per Word)

1. **Appearance Phase** (0.4s)
   - Word appears at 3.0x scale
   - Scales down to 1.0x using easing function
   - Smooth deceleration creates impact effect

2. **Hold Phase** (0.2s)
   - Word remains at 1.0x scale
   - Provides reading time

3. **Exit Phase** (0.2s)
   - Linear scale animation from 1.0x to 0.1x
   - Word fades out quickly
   - Visibility set to false

4. **Next Word**
   - Immediately triggers next word animation
   - No gap between word sequences

**Total Duration**: ~2.4 seconds (0.8s per word × 3 words)

#### Code Implementation Details

```java
// Word sequence
String[] words = {"Ready", "for", "Fight!"};

// Animation stages per word:
1. Scale in: 3.0f → 1.0f (0.4s, with easing)
2. Pause: (0.2s)
3. Scale out: 1.0f → 0.1f (0.2s, linear)

// State management
GameStateService.markReadyPromptFinished() 
// Called after all animations complete
```

**Resource Management:**
- Labels are removed from stage after animation completes
- Font resources are properly disposed
- Cleanup occurs 0.1s after final word animation

--- 

## Wave UI 


Wave UI manages player awareness of wave progression and difficulty pacing. It displays current and upcoming wave information, including boss indicators. The UI automatically updates as waves advance, providing clear visual and textual feedback. For the final boss wave, a distinct animation and colour scheme emphasise the event’s importance. Its purpose is to help players anticipate challenges, plan defences, and maintain situational awareness without breaking gameplay flow.

---

## Weather System

The game features a dynamic weather system that randomly switches between different weather conditions, affecting the visual atmosphere and potentially gameplay mechanics.

### Weather Types

#### 1. **Sunny** (Default/Clear Weather)
- Standard visibility conditions
- No environmental effects on units
- Clear blue skies with normal lighting
- No weather UI display (default state)

#### 2. **Plasma Storm**
- Display text: "Weather: Plasma Storm"
- Dramatic visual effects with electrical/plasma atmospheric elements
- Dark shadowy entities appear on the battlefield
- Enhanced sci-fi aesthetic with energy effects
- Purple and blue electrical discharge effects
- May affect tower targeting or enemy behavior

### Weather UI Implementation

The weather status is displayed as a text overlay in the center-upper portion of the game screen:

**Display Format:**
```
Weather: [Weather Type]
```

**UI Characteristics:**
- Updates dynamically when weather changes
- Semi-transparent display to maintain visibility of gameplay
- Only appears during active weather conditions (not during Sunny)
- Positioned to avoid interfering with core gameplay elements

### Weather Transition System
- Weather changes occur randomly throughout gameplay
- Smooth transitions between weather states
- Visual notifications trigger when weather changes
- System operates independently from combat/wave mechanics

## Technical Implementation

### Animation System
- **Frame Rate**: 60 FPS (0.016s per frame)
- **Timer System**: LibGDX Timer.Task for scheduled updates
- **Easing Functions**: Custom easing for smooth animations
- **State Callbacks**: Runnable callbacks for animation completion

### UI State Management
```java
// States
- Ready prompt active → UI elements hidden
- Combat active → Non-essential UI hidden
- Between waves → Full UI visible

// Services
GameStateService.markReadyPromptFinished()
// Signals completion of ready animation
```

### Resource Management
- Font loading with fallback system
- Proper disposal of fonts after use
- Label cleanup after animations
- Memory-efficient actor management

# UML Diagram

<img width="975" height="623.7" alt="image" src="https://github.com/user-attachments/assets/2a8b05f7-7ba3-4032-ad12-5af63fa5f4ac" />

<img width="981.4" height="828.3" alt="image" src="https://github.com/user-attachments/assets/3cbe0232-b7ab-4d5c-b81c-3986794581ae" />


