# Homebase Healing Function

## Overview

The Homebase Healing Function is an automatic health regeneration system integrated with visual feedback and numerical display. After the homebase remains undamaged for 8 seconds, the system automatically restores 5 health points every 4 seconds. When healing triggers, `HomebaseHealingEffectComponent` displays a green pulsating effect and optional video overlay, while `DamagePopupComponent` shows green restoration values (such as "+5") above the homebase. The entire system is driven by `HomebaseRegenerationComponent`, which monitors the damage timer, manages regeneration logic, and automatically stops recovery at full health. All components collaborate through the event system, ensuring the homebase can naturally regenerate during combat lulls, providing clear visual feedback and strategic health management for players.
<img width="364" height="326" alt="Image" src="https://github.com/user-attachments/assets/d6c3a09f-383f-4922-90ec-cad07aff52dd" />

## Core Components

### HomebaseRegenerationComponent
The core logic component controlling automatic recovery, responsible for monitoring the damage timer and triggering health restoration.
- **Regeneration rules**: Starts recovery after 8 seconds without damage, restores 5 health points every 4 seconds
- **Damage detection**: Listens for `updateHealth` events, resets recovery timer when health decreases
- **Health limit**: Automatically stops at full health, preventing over-regeneration
- **Event triggering**: Notifies other components to display recovery effects through `showDamage` events (negative values)

### HomebaseHealingEffectComponent
Handles visual feedback during homebase recovery, providing green pulsating effects and optional video overlay.
- **Color pulsation**: Displays green gradient animation (RGB: 0.3-0.6, 1.0, 0.3-0.6) within 0.5 seconds, achieving smooth transitions through sinusoidal wave modulation
- **Graceful degradation**: Automatically falls back to pure color effects if video resources are unavailable

### DamagePopupComponent
A UI component displaying floating numerical values for showing damage and recovery values.
- **Color encoding**: Damage in red, recovery in green (with "+" prefix)
- **Animation effect**: Numbers float upward by 24 pixels, fading out within 0.6 seconds
- **Screen projection**: Converts world coordinates to screen coordinates, ensuring numbers display correctly above the homebase
- **Event response**: Listens for `showDamage` events, positive numbers show damage, negative numbers show recovery

### PlayerCombatStatsComponent
Component storing homebase combat data, managing health upper and lower limits.
- **Health management**: Maintains current health, maximum health, and base attack power
- **Event broadcasting**: Triggers `updateHealth` events whenever health changes
- **Boundary protection**: Limits health range between 0 and maximum value
- **Game over**: Triggers game failure logic when health reaches zero

## Lifecycle

### Initialization Phase
1. `PlayerFactory.createPlayer()` adds all required components when creating the homebase entity:
   - `PlayerCombatStatsComponent` loads initial health from configuration files
   - `HomebaseRegenerationComponent` registers as listener and initializes timer
   - `HomebaseHealingEffectComponent` acquires texture component reference, attempts to load video resources
   - `DamagePopupComponent` prepares font and stage resources

2. Each component establishes event listeners in the `create()` method:
   ```
   HomebaseRegenerationComponent → listens for "updateHealth" (detects damage)
   HomebaseHealingEffectComponent → listens for "updateHealth" and "showDamage" (detects recovery)
   DamagePopupComponent → listens for "showDamage" (displays values)
   ```

### Runtime Loop
1. **Damage detection**: When the homebase is attacked, `PlayerCombatStatsComponent.setHealth()` triggers `updateHealth` event, `HomebaseRegenerationComponent` resets the damage timer and pauses recovery state.

2. **Recovery countdown**: Each frame, `HomebaseRegenerationComponent.update()` checks elapsed time:
   - If time since last damage ≥ 8 seconds and time since last recovery ≥ 4 seconds, execute `regenerateHealth()`
   - Calculate actual recovery amount (not exceeding maximum health)
   - Call `combatStats.addHealth(actualRegenAmount)` to increase health

3. **Visual feedback trigger**: `regenerateHealth()` triggers `showDamage` event (passing negative value like -5), then:
   - `HomebaseHealingEffectComponent.onDamageShow()` detects negative value, calls `showHealingEffect()`
   - Sets green base color, starts video overlay (if available)
   - `DamagePopupComponent.onShowDamage()` creates green "+5" label and adds upward floating animation

4. **Animation update**: `HomebaseHealingEffectComponent.update()` over the next 0.5 seconds:
   - Updates pulsating color intensity each frame (using sinusoidal wave function)
   - After countdown ends, calls `returnToNormal()` to restore original white

5. **Cleanup**: Numerical label automatically removes after 0.6 seconds, color effect restores after 0.5 seconds, video overlay stops playing.

## Visual Effects Composition

### Color Pulsation Effect
- **Base color**: Green RGB(0.3, 1.0, 0.3) representing life energy
- **Animation algorithm**: 
  ```
  alpha = 0.5 + 0.5 * sin(progress * π * 4)
  R/B = 0.3 + alpha * 0.3  // range: 0.3 → 0.6
  G = 1.0                  // maintains maximum green intensity
  ```
- **Duration**: 0.5 seconds, timer can be refreshed/stacked with each recovery
- **Rendering method**: Modulates homebase texture through `SwitchableTextureRenderComponent.setColor()`

### Floating Numerical Values
- **Text content**: Green "+5" or other recovery amounts
- **Font scaling**: 4x base size, ensuring visibility
- **Animation parameters**:
  - Upward float distance: 24 pixels
  - Duration: 0.6 seconds
  - Transparency: linear fade from fully opaque
- **Coordinate conversion**: World coordinates → camera projection → screen UI coordinates

### Texture Switching Support
- `SwitchableTextureRenderComponent` allows homebase to use different textures across maps (e.g., `homebase1.png` vs `homebase2.png`)
- Color modulation doesn't change the texture itself, only applies temporary filter during rendering
- `HomebaseDamageEffectComponent` can coexist with healing effects, separately handling red damage and green recovery

## Integration in Game Areas

### ForestGameArea (Map One)
```java
Entity newPlayer = PlayerFactory.createPlayer("images/homebase1.png", 1.88f, healthBar);
spawnEntity(newPlayer);
```
- **Texture**: `homebase1.png`, scaled 1.88x
- **Position**: Map-specified homebase coordinates
- **Components**: Automatically includes complete recovery and visual feedback system

### ForestGameArea2 (Map Two)
```java
Entity newPlayer = PlayerFactory.createPlayer("images/homebase2.png", 3f, healthBar);
spawnEntity(newPlayer);
```
- **Texture**: `homebase2.png`, scaled 3x (adapted to different map sizes)
- **Health bar**: Can pass custom `HealthBarComponent` configuration
- **Consistency**: Recovery logic maintains identical rules across all maps

### Configuration File Dependencies
- `configs/player.json`: Defines homebase initial health and maximum health
- Recovery constants hardcoded in `HomebaseRegenerationComponent`:
  ```java
  TIME_WITHOUT_DAMAGE_REQUIRED = 8f;  // 8 seconds without damage to start recovery
  REGENERATION_INTERVAL = 4.0f;        // regenerate every 4 seconds
  REGENERATION_AMOUNT = 5;             // restore 5 health per recovery
  ```

## Gameplay Safeguards

### Damage Interruption Protection
- **Instant response**: Any damage immediately resets `lastDamageTime` and stops recovery state
- **Prevent abuse**: Even 1 point of damage restarts the 8-second countdown
- **Transparent feedback**: Log records "Regeneration paused" for debugging convenience

### Health Boundary Checks
- **Upper limit protection**: `Math.min(REGENERATION_AMOUNT, maxHealth - currentHealth)` ensures not exceeding maximum
- **Lower limit protection**: `PlayerCombatStatsComponent.setHealth()` automatically limits minimum to 0
- **Full health optimization**: Skips recovery calculation when full health is detected, reducing unnecessary event triggers

### Event System Decoupling
- **Loose coupling**: Components communicate through events, not directly referencing each other
- **Fault-tolerant design**: 
  - Automatically falls back to color effects when video resources are missing
  - `DamagePopupComponent` safely skips when parameters are null
  - Video overlay reflection failure doesn't affect core functionality
- **Single responsibility**: Each component only handles specific responsibilities (logic, visuals, UI)

### Performance Optimization
- **Conditional rendering**: Healing effects only active during 0.5-second recovery window
- **Timer optimization**: Uses millisecond timestamps to avoid floating-point accumulation errors
- **Texture reuse**: Color modulation doesn't require additional texture resources
- **Event filtering**: Only triggers `updateHealth` when health actually changes

### Debug Support
- **Detailed logging**: Records recovery triggers, effect activation, state changes
- **Public query methods**:
  ```java
  HomebaseRegenerationComponent.isRegenerating()           // whether currently in recovery state
  HomebaseRegenerationComponent.getTimeSinceLastDamage()  // time elapsed since last damage
  HomebaseRegenerationComponent.getTimeUntilNextRegen()   // countdown until next recovery
  HomebaseHealingEffectComponent.isShowingHealingEffect() // whether currently showing effect
  ```
- **Configurable constants**: All time and numerical parameters use named constants, facilitating balance adjustments

### Game Over Integration
- **Failure detection**: When health reaches zero, `PlayerCombatStatsComponent` triggers game over flow
- **Cleanup order**: Clears all waves first, then displays game over screen, ensuring entity components remain accessible for score calculation
- **State persistence**: Recovery system doesn't depend on global state, each entity manages independently

# UML Diagram
<img width="1117" height="1166" alt="image" src="https://github.com/user-attachments/assets/b57ad92d-bd69-4165-9616-f307c5efd463" />
