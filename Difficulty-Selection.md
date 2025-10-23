The provided game contains support for user settings, which are accessible through the Settings screen.

## Key Components
- `Difficulty`: Contains multiplier for each EASY, MEDIUM, HARD difficulty
- `MapSelectionDisplay`: Display screen for difficulty selection alongside map selection

## Functionalities
- Choosing which difficulty to play, EASY, MEDIUM, HARD

## Usage Guidelines
For Players : 
- During map or level selection, player able to choose between 3 difficulties, easy ,normal(medium), or hard(hard). Player press 'play' button and the map alongside the difficulty that has been selected will be loaded into the game.

## UML Diagram

This diagram depicts the workflow of the game's difficulty selection flow

<img width="641" height="789" alt="XPFFRjim3CRlVWeYfsJe4oI75MdMhS1I3FDXPzPYR2AoP51KZMpOkq-MqpH_F1J8YTz7-aVgotrG58sjXQ_O4cnuj-CgMZr0IPOgPU_WqVg-A9JLqeUki6VNeM0BBrZjQ_7HcGTllK3ViDAPZgdjbVMmzc98Hi-BJKrJdgjPbkj6rpPUp1Fn_VcO8gzM5CiV5W-KcZ2wgg40DRQqAfOR3brIO8liO4ikhjwz8QyLOFPCVTvv" src="https://github.com/user-attachments/assets/89f91e4f-7ee1-4120-b4a9-a0867dcf17a4" />

The diagram outlines the game's difficulty selection flow: launching the game, navigating through the main menu to select 'New Game', and presenting the difficulty options. Picking Easy, Normal or Hard adjusts player health, enemy strength, resource availability and spawn rates accordingly. After the choice is made, these settings are saved, the game world initializes with the selected parameters, and gameplay begins.