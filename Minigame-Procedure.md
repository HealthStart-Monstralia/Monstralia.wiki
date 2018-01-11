**Work in progress**

## Components
### A minigame is composed of the following:
1. A specific manager that handles the game's process
2. A UI Canvas
3. Stickers
4. Creation of Minigame Asset Data
5. Back Button
6. Usage of GameManager
7. Usage of SoundManager
8. A tutorial in the beginning of the game, teaching the player how to play

## Process
1. Create a scene in the _Scenes folder and under the appropriate part of the island (e.g. Brainbow belongs in BrainstormLagoon). Make sure the name of the Scene matches exactly what is defined under the DataType script.
2. Create a Canvas with the following settings:
  * **Canvas:** Render Mode: Screen Space - Camera
  * **Canvas:** Render Camera: Main Camera
  * **Canvas:** Sorting Layer: UI
  * **Canvas Scaler:** UI Scale Mode: Scale with Screen Size
  * **Canvas Scaler:** Reference Resolution: X 768 Y 1024
  * **Canvas Scaler:** Screen Match Mode: Match Width or Height
  * **Cancas Scaler:** Match: 1

3. Add a back button using the prefab.
4. Inside that scene create a GameObject with a manager script.
5. In the manager script, inherit from AbstractGameManager and implement abstract functions from it.
6. Ensure the manager script is a singleton.
7. Create your assigned game.
8. Call Game Manager functions to give the player stars, a sticker, and new levels.
9. In _Scripts>Data>Minigames_, create a Minigame Asset by right-clicking _Create>Data>Minigame Data_ and assign the variables if applicable.

## Important Notes
1. If a review is pending, review manager will intercept the game in the beginning and pause it until the review is finished. Please check that your game manager does not run the game during the Awake() call. You can setup the game elements, but please run the game during the PregameSetup() function.