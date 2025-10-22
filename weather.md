
## Plasma Weather System

### Overview

The **Plasma Weather System** introduces dynamic environmental events that cycle between calm and hazardous storm phases. Players must react to shifting battlefield conditions, as plasma storms threaten structures and enemies alike, while calm periods allow recovery and strategic repositioning.

### Core Mechanics

* Periodic **plasma storms** blanket portions of the map with destructive energy strikes.
* **Calm windows** provide time for rebuilding and repositioning towers.
* **Visual telegraphs** warn players of incoming strikes with limited reaction time.
* A **HUD weather badge** displays the current storm phase and next danger period.
* The weather system runs autonomously after being initialized in `ForestGameArea`.

### Key Components

* **Dynamic Weather Control:**
  `PlasmaWeatherController.update()` manages the weather cycle, transitioning between sunny and plasma phases while scheduling plasma strikes through `switchWeather()` and `queueStrike()`.
  *(Refs: `PlasmaWeatherController.java:47, 50, 90`, `ForestGameArea.java:494`)*

* **Strike Warning & Impact:**
  `PlasmaWarningComponent.update()` visualizes strike warnings.
  `PlasmaStrikeComponent.update()` handles descent animation.
  `PlasmaImpactComponent.update()` manages explosion visuals and cleanup.
  *(Refs: `PlasmaWarningComponent.java:53`, `PlasmaStrikeComponent.java:69`, `PlasmaImpactComponent.java:54`)*

* **Damage Resolution:**
  `ForestGameArea.handlePlasmaImpact()` removes towers/enemies caught in the blast, triggered by `PlasmaWeatherController.spawnStrike()`.
  *(Refs: `ForestGameArea.java:648`, `PlasmaWeatherController.java:101`)*

* **HUD Integration:**
  `WeatherStatusDisplay.create()` registers the UI overlay, while `update()` continuously refreshes text via `getCurrentWeatherLabel()`.
  *(Refs: `WeatherStatusDisplay.java:20, 39`, `PlasmaWeatherController.java:135`)*

* **Game-Area Synchronization:**
  A passive weather entity spawned by `ForestGameArea.create()` ensures storms update even when waves are paused.
  *(Ref: `ForestGameArea.java:500`)*

### Key Code References

* `source/core/src/main/com/csse3200/game/components/effects/PlasmaWeatherController.java`
* `source/core/src/main/com/csse3200/game/components/effects/PlasmaWarningComponent.java`
* `source/core/src/main/com/csse3200/game/components/effects/PlasmaStrikeComponent.java`
* `source/core/src/main/com/csse3200/game/components/effects/PlasmaImpactComponent.java`
* `source/core/src/main/com/csse3200/game/areas/ForestGameArea.java`
* `source/core/src/main/com/csse3200/game/components/maingame/WeatherStatusDisplay.java`

