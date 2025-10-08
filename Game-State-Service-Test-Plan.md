# Overview

SonarCloud Coverage: 82.7%

# Unit Tests

- Verify that the getStars, setStars, and updateStars methods all work as intended.
- Verify that setting the selected hero works correctly through setSelectedHero
- Verify that awarding stars by score works correctly through setBase, rewardStarsByScore and rewardStarsOnWin

# Behavioural Tests

## Hero Unlocks

- After winning and acquiring stars, check that unlocking heroes works as intended by pressing an unlock button in the upgrade menu and selecting the hero
- Test by checking that the unlocked hero appears in game

## Hero Selection

- After heroes are unlocked, check that the service correctly selects the correct hero after selecting them in the upgrade menu
- Test by swapping between heroes each round and checking if the selected hero is correct