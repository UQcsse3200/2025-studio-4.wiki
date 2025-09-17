# Introduction
The classes HeroOneShotFormSwitchComponent and HeroUpgradeComponent were created to add in additional functionality to the hero. HeroOneShotFormSwitchComponent is solely a UI change which changes the visuals of the weapon whilst HeroUpgradeComponent has the functionality to upgrade the hero. In addition, the ForestGameArea class has been created to ensure that the hero is not placed in an invalid area (e.g. the path). Futhermore, a powerup where the hero's damage is multiplied by a certain amount has been implemented in the HeroUltimateComponent and UltimateButtonComponent classes. To do this, the HeroUltimateComponent and UltimateButtonComponent components have been added to the HeroFactory. This document will go over the implementation of the powerups and the hero's upgrade.
# Key Features
- Weapon change: Add more variety to the game by adding a greater range of weapons to use
- Upgrades: Increase strategy and diversification of options by providing options to make the hero stronger
- Powerups: Increase strategy by giving a short time frame where the damage provided by the hero increases
# Usage
## Weapon Change
By pressing the '2' key, the hero will switch between weapons. This will have no impact on the gameplay apart from the UI change. All functionality is in the HeroOneShotFormSwitchComponent class
## Upgrades
By pressing the 'p' key, the hero will attempt to be upgraded. If the currency value is greater than or equal to the cost to upgrade the hero, the damage done by the projectiles fired by the increases by 10 and the cost is deducted from the currency value. If the currency value is less than the cost, the upgrade is not completed and a message is displayed telling the user that there is not enough currency to complete the upgrade.

```java
    private void tryUpgrade() {
        if (level >= maxLevel) {
            Gdx.app.log("HeroUpgrade", "failed: max level");
            entity.getEvents().trigger("upgradeFailed", "Already at max level");
            return;
        }

        if (player == null || wallet == null) {
            // Fallback: try to find player again
            if (player == null) player = findPlayerEntity();
            wallet = (player != null) ? player.getComponent(CurrencyManagerComponent.class) : null;

            if (player == null || wallet == null) {
                Gdx.app.log("HeroUpgrade", "failed: player or wallet not ready");
                entity.getEvents().trigger("upgradeFailed", "Player or wallet not ready");
                return;
            }
        }

        int nextLevel = level + 1;
        int cost = getCostForLevel(nextLevel);

        if (!wallet.canAffordAndSpendCurrency(Map.of(costType, cost))) {
            Gdx.app.log("HeroUpgrade", "failed: not enough " + costType + ", need=" + cost);
            entity.getEvents().trigger("upgradeFailed", "Not enough " + costType);
            return;
        }

        level = nextLevel;
        applyStatGrowth(level);
        Gdx.app.log("HeroUpgrade", "success: level=" + level + ", cost=" + cost);
        entity.getEvents().trigger("upgraded", level, costType, cost);
    }
```
## Powerups
By clicking the powerup button that is shown on the UI, the powerup will be activated. When this happens, if there is enough currency, the hero will do double damage for 5 seconds, else, a message will be displayed stating that there is not enough currency to purchase the powerup. 

```java
/**
     * Handles ultimate activation request:
     * - Validates state and wallet.
     * - Attempts to spend required currency.
     * - If successful, activates the ultimate.
     */
    private void onRequest() {
        if (active) return;

        if (upgrade == null) {
            // No upgrade component → allow free ultimate (useful for testing)
            activateNow();
            return;
        }

        CurrencyManagerComponent wallet = (upgrade != null) ? upgrade.getWallet() : null;

        if (wallet == null) {
            // Wallet not ready → broadcast failure
            entity.getEvents().trigger("ultimate.failed", "Wallet not ready");
            return;
        }

        // Attempt to spend currency
        boolean ok = wallet.canAffordAndSpendCurrency(Map.of(CurrencyType.METAL_SCRAP, ULT_COST));
        if (!ok) {
            entity.getEvents().trigger("ultimate.failed", "Not enough " + CurrencyType.METAL_SCRAP);
            return;
        }

        // Payment succeeded → activate ultimate
        activateNow();
    }
```
# UML Diagram
<img width="928" height="529" alt="image" src="https://github.com/user-attachments/assets/ed63f6de-fa6b-4782-b622-15796273c3d9" />

# Sequence Diagram
## Upgrade Hero
<img width="533" height="502" alt="image" src="https://github.com/user-attachments/assets/dfee51d0-09a0-4e88-a5a1-7a651075b945" />
## Activate Powerup
<img width="720" height="615" alt="image" src="https://github.com/user-attachments/assets/8ca8f679-1c8f-4b87-abc4-13879410d57f" />