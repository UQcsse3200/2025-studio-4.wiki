# Enemy Types
## Grunt Enemy
The grunt is a basic medium weight enemy type, nothing spectacular about them but you cannot forget them.

<img width="300" height="300" alt="base_enemy" src="https://github.com/user-attachments/assets/ed2d61ff-1607-49b8-9da8-b5b444f88266" />

## Tank Enemy
The tank is a slow moving heavyweight, designed as a formidable foe which will require a lot of firepower to take down. Be careful if it makes it to your base, it packs quite a punch!

<img width="300" height="300" alt="tank_enemy" src="https://github.com/user-attachments/assets/ba33ac11-7411-4e5f-9862-da57df7b6d88" />

## Drone Enemy
The drone is a lightweight flying enemy type, designed to move quickly across the path and with low health and damage stats. Make sure not to get overwhelmed by these guys!

<img width="300" height="300" alt="drone_enemy" src="https://github.com/user-attachments/assets/34c465ba-52ae-4e49-80a4-c5e205c34c66" />

***

# Test Plan
## Sprint 1
1. Ensure that textures for each enemy type are being imported and applied correctly, this will be done visually while the game is running.
2. Ensure that enemy types are dealing correct damage, moving at correct speeds, and have correct healths, this will be done with unit tests.
3. Ensure that enemies do not collide with each other, this will be done visually while the game is running.
4. Ensure that enemies follow their target, this will be done visually while the game is running.
5. Ensure enemies die correctly, this will be done with both visual and unit tests.
6. Ensure enemy stats update when changing difficulty, this will be done with unit tests.
7. Ensure that enemy damage scales appropriately with resistances and weaknesses, this will be done with unit tests.
8. Ensure that a win/lose condition is enforced, this will be done with unit tests.