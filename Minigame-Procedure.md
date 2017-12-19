**Work in progress**

## Components
### A minigame is composed of the following:
1. A specific manager that handles the game's process
2. Stickers
3. Creation of Minigame Asset
4. Back Button
5. Usage of GameManager
6. Usage of SoundManager
7. A tutorial in the beginning of the game, teaching the player how to play

## Process
1. Create a scene in the _Scenes folder.
2. Add a back button using the prefab.
3. Inside that scene create a GameObject with a manager script.
4. In the manager script, inherit from AbstractGameManager and implement abstract functions from it.
5. Ensure the manager script is a singleton.
6. Create your assigned game.
7. Call Game Manager functions to give the player stars, a sticker, and new levels.
8. In _Scripts>Data>Minigames_, create a Minigame Asset by right-clicking _Create>Data>Minigame Data_ and assign the variables if applicable.

## Important Notes
1. If a review is pending, review manager will intercept the game in the beginning and pause it until the review is finished. Please check that your game manager does not run the game during the Awake() call. You can setup the game elements, but please run the game during the PregameSetup() function.