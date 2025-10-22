

## MAPUI

**Combat UI Optimization:**
- Certain UI elements are automatically hidden during active combat
- This reduces visual clutter and improves gameplay focus
- Essential information (resources, tower selection) remains visible
- UI state is managed through the game state service

---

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
sequenceDiagram
    title Ready for Fight Animation (3 words: "Ready" → "for" → "Fight!")
    participant Player as Player
    participant Game as GameStateService
    participant Anim as ReadyPromptManager/AnimationController
    participant UI as UIManager/Stage
    participant Font as FontManager
    participant Ease as EasingFunction
    participant T as Timer.Task

    Player->>Anim: startReadyPrompt()
    Anim->>Font: load("arial_black_32.fnt") with fallback
    Font-->>Anim: BitmapFont (or default)

    loop for word in ["Ready","for","Fight!"]
        Anim->>UI: createLabel(word, color=RGB(246,255,205), pos=center, scale=3.0x, visible=true)
        UI-->>Anim: Label ref

        %% Appearance Phase (0.4s, easing)
        Anim->>Ease: apply scale 3.0x → 1.0x (0.4s, decel)
        Ease-->>UI: setScaleProgressively()
        UI-->>Anim: onScaleDone()

        %% Hold Phase (0.2s)
        Anim->>T: schedule(0.2s hold)
        T-->>Anim: hold finished

        %% Exit Phase (0.2s, linear)
        Anim->>UI: animate scale 1.0x → 0.1x (0.2s, linear) + fadeOut
        UI-->>Anim: onExitDone()

        %% Cleanup
        Anim->>UI: removeLabel(word)
    end

    %% Finalize
    Anim->>T: schedule(0.1s cleanup)
    T-->>Anim: cleanup tick
    Anim->>Font: dispose()  %% if dedicated font not reused
    Anim->>Game: markReadyPromptFinished()

sequenceDiagram
    title Dynamic Weather System (Sunny / Plasma Storm)
    participant Game as GameLoop (60 FPS)
    participant Weather as WeatherSystem
    participant RNG as WeatherRandomizer
    participant FX as WeatherEffectManager
    participant UI as UIManager/Overlay
    participant Rules as GameplayRulesAdapter

    Game->>Weather: init()
    Weather->>RNG: seed()
    RNG-->>Weather: ok

    loop runtime
        Game->>Weather: tick(dt=0.016)
        alt need transition check (random interval)
            Weather->>RNG: rollNextWeather()
            RNG-->>Weather: WeatherType (Sunny | PlasmaStorm)

            alt WeatherType == Sunny
                Weather->>FX: transitionTo(Sunny)  // smooth fade-out prior FX
                FX-->>Weather: onTransitionComplete()
                Weather->>UI: hideWeatherText()  // default state no overlay
                Weather->>Rules: applyModifiers(None) // no gameplay effect
            else WeatherType == PlasmaStorm
                Weather->>FX: transitionTo(PlasmaStorm)
                FX-->>Weather: onTransitionComplete()
                Weather->>UI: showText("Weather: Plasma Storm", semiTransparent, center-top)
                Weather->>Rules: applyModifiers(PlasmaStorm) 
                note right of Rules: e.g., targeting bias, enemy behavior tweak (if enabled)
            end

            Weather-->>Game: onWeatherChanged(notification)
        else no change
            Weather-->>Game: continue
        end
    end
