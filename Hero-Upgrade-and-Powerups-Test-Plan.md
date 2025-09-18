# Overview
This test plan focuses on the ability to switch the weapon, upgrade the hero and to activate the powerup. Testing covers unit test, integration tests and visual/manual checks to ensure the in-game functionality is both correct and observable.
# 1. Testable Features
## 1.1 HeroUltimateComponentDoubleDamageTest
- **Objective:** Tests that the powerup functions as expected (does double damage for a limited time frame)
- **Tests:**
> - **walletCantAfford_ShouldNotActivate:** Ensures that if there is not enough currency to pay for the powerup, the powerup does not activate
> - **walletOk_ActivateThenExpire_ShouldRestoreDamage:** Ensures that if there is enough currency to pay for the powerup, the powerup is activated for a certain amount of time and then deactivates back to standard settings when that time is up
## 1.2 HeroUpgradeComponentTest
- **Objective:** Ensures that when the hero is upgraded, it behaves as expected
- **Tests:**
> - **upgradeSuccess_shouldDeductCost_applyGrowth_andTriggerUpgradedEvent:** Ensures that if there is enough currency to purchase the upgrade, the hero's damage increases by 10 and the cost is deducted from the currency balance
> - **upgradeFail_whenNotEnoughCurrency_shouldTriggerUpgradeFailed:** Ensure that if there is not enough currency to purchase the upgrade, there is no changes to the hero's stats and there is no deduction from the currency balance
> - **upgradeFail_whenAtMaxLevel_shouldTriggerUpgradeFailed:** Ensures that if the hero is already at the max level, there is no change to the hero's stats and there is no deduction from the currency balance
## 1.3 HeroUpgradeWalletIntegrationTest
> - **upgradeTwice_shouldDeductWalletAndGrowStats_andFireUpgradedEvents:** Ensures that the currency balance decreases by the correct amount each time
> - **upgradeAtMaxLevel_shouldNotDeductAndShouldFailEvent:** Ensures there is no change in currency balance if the hero is already at max level
> - **upgradeWhenNotEnoughFunds_shouldNotDeductAndShouldFailEvent:** Ensures that there is no change in hero damage stats or currency balance if the currency balance is less than the cost to upgrade the hero
# 2. Non-testable Features
## 2.1 HeroOneShortFormSwitchComponent
- To demonstrate hero weapon switching, when the player switches the hero’s weapon the on-screen hero sprite and the projectile (bullet) sprite both change to the corresponding textures. It has been verified in gameplay that the hero’s texture updates immediately and the newly fired bullets use the new projectile texture.
## 2.2 HeroClickableComponent
- To demonstrate the hero UI design, once the hero is placed on the map a prompt is displayed reminding the player to press keys 1, 2, or 3 to switch weapons. In addition, when the player left-clicks on the hero, the UI displays the hero’s current damage and level on screen.