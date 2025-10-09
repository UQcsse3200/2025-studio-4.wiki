## Hero Customisation

The **Hero Customisation system** allows players to personalize their hero units with different visual appearances, weapon types, and sound effects. This feature enhances player expression and gameplay variety while maintaining combat balance across all customisation options.

### System Overview

Hero customisation provides three independent customisation categories that persist across game sessions through saved settings:

* **Hero Skins:** Visual appearance of the hero character
* **Hero Weapons:** Bullet/projectile appearance
* **Weapon Sounds:** Audio effects for hero attacks

All customisation options are cosmetic and do not affect gameplay mechanics, ensuring fair competitive balance while allowing creative personalization.

### System Architecture & Components

**Core Components:**
* HeroCustomizationComponent: Main component managing hero appearance updates
* UserSettings: Persistent storage for player customisation preferences
* SettingsMenuDisplay: UI interface for selecting customisation options
* HeroFactory: Integration point where customisation is applied to hero entities
* Asset Management: Texture and sound path resolution system

**Customisation Categories:**
**Hero Skins (6 Options):**
1. Default - Standard hero appearance (images/hero/Heroshoot.png)
2. Warrior - Warrior-class skin (images/hero/warrior_skin.png)
3. Mage - Mage-class skin (images/hero/mage_skin.png)
4. Archer - Archer-class skin (images/hero/archer_skin.png)
5. Assassin - Assassin-class skin (images/hero/assassin_skin.png)
6. Samurai - Samurai-class skin (images/hero/samurai_skin.png)

**Hero Weapons (4 Options):**
1. Default - Standard bullet (images/hero/Bullet.png)
2. Normal Sword - Sword projectile (images/hero/normal_sword_bullet.png)
3. Weapon 2 - Alternative projectile (images/hero/weapon2_bullet.png)
4. Weapon 3 - Alternative projectile (images/hero/weapon3_bullet.png)

**Weapon Sounds (4 Options):**
1. Default - Standard sound (sounds/weapon_default.ogg)
2. Sound 1 - Alternative sound (sounds/weapon_sound1.ogg)
3. Sound 2 - Alternative sound (sounds/weapon_sound2.ogg)
4. Sound 3 - Alternative sound (sounds/weapon_sound3.ogg)

### Technical Implementation

**Settings Persistence:**
'''java
// UserSettings.java
public static class Settings {
    public String heroSkin = "default";
    public String heroWeapon = "default";
    public String heroEffect = "default";
}
'''
**Dynamic Application:**
* Customisation applied on hero entity creation
* Real-time updates via event system when settings change
* Preserves rotation angle during texture swaps
* Compatible with both RotatingTextureRenderComponent and TextureRenderComponent

**Event System:**
'''java
entity.getEvents().addListener("settingsChanged", this::onSettingsChanged);
'''
### File Management

**Component Files:**
* com.csse3200.game.components.hero.HeroCustomizationComponent.java - Core customisation logic
* com.csse3200.game.components.settingsmenu.SettingsMenuDisplay.java - UI interface
* com.csse3200.game.files.UserSettings.java - Settings storage
* com.csse3200.game.entities.factories.HeroFactory.java - Integration point

**Asset Directories:**
* Hero Skins: source/core/assets/images/hero/*.png
* Weapon Projectiles: source/core/assets/images/hero/*_bullet.png
* Sound Effects: source/core/assets/sounds/weapon_*.ogg

### Usage Guidelines
**For Developers**
1. **Add new skin option:**

