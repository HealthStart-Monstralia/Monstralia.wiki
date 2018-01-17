## Components
### A minigame is composed of the following:
1. A specific manager script that handles the game's flow and process
2. A UI Canvas
3. Stickers
4. Minigame Asset Data
5. Back Button
6. Usage of GameManager (for levelup and countdown calling)
7. Usage of SoundManager (for queueing voice overs and playing sound effects)
8. A tutorial in the beginning of the game, teaching the player how to play
9. A review version of the game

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

3. Add a back button using the prefab under the Canvas you created.
4. Inside that scene create a GameObject with a manager script.
5. In the manager script, inherit from AbstractGameManager and implement abstract functions from it.
```Csharp
// Example class
public class BrainbowGameManager : AbstractGameManager {
    // Some code here

    public override void PregameSetup () {
        // Code here
    }

    // Code here
}
```
6. Ensure the manager script is a singleton by inserting the following code in the Awake function:
```Csharp
void Awake () {
    // Singleton
    if (instance == null) {
        instance = this;
    } else if (instance != this) {
        Destroy (gameObject);
    }
}
```
Afterwards create the instance variable that follows the same class as your manager.
```Csharp
private static BrainbowGameManager instance;
```
Create a static function that returns the instance of the class.
```Csharp
public static BrainbowGameManager GetInstance() {
	return instance;
}
```

7. Develop the game with your manager script handling the game flow.
8. Call Game Manager functions to level up, give a sticker, and unlock new levels. Use other managers as a reference.
9. In _Scripts>Data>Minigames_, create a Minigame Asset by right-clicking _Create>Data>Minigame Data_ and assign the variables if applicable. Inside Game Manager, assign the minigame data to Minigame Asset Data.
10. When creating any scripts specific to the minigame, please prefix it with the name. For example, Brainbow scripts are prefixed with Brainbow.

## Useful functions to use

### Countdown
```Csharp
public IEnumerator DisplayCountdown () {
        GameManager.GetInstance ().StartCountdown ();
	yield return new WaitForSeconds (3.5f);
	// Insert start game function here
}
```

### Updating the score gauge using the current score and maximum score
```Csharp
    void UpdateScoreGauge () {
        if (scoreGauge.gameObject.activeSelf)
            scoreGauge.SetProgressTransition ((float)score / scoreGoal);
    }
```

### Gameover
GameOver (DataType.GameEnd) is a function that is defined in AbstractGameManager designed to handle showing the endgame screen.
```Csharp
    // Player reached goal
    if (score >= scoreGoal) {

        // If level one, give player a sticker and complete the level, 
        // otherwise complete the level normally.
        if (difficultyLevel == 1) {
            GameOver (DataType.GameEnd.EarnedSticker);
        } else {
            GameOver (DataType.GameEnd.CompletedLevel);
        }
    } 
        
    // Player did not reach goal, show game over
    else {
        GameOver (DataType.GameEnd.FailedLevel);
    }
```

### Creating the player monster
monsterCreator is a CreateMonster variable on a GameObject. It returns the Monster script on the instantiated monster.
```Csharp
GameObject monsterObject = monsterCreator.SpawnPlayerMonster ().gameObject;
```

### Play SFX, Voiceover, or Music from SoundManager
clip is an AudioClip variable.
```Csharp
SoundManager.GetInstance().PlayVoiceOverClip(clip);     // Play voiceover.
SoundManager.GetInstance().AddToVOQueue(clip);          // Add voiceover to queue and play it, SoundManager will play next VO once current VO is done.
SoundManager.GetInstance().ChangeBackgroundMusic(clip); // Change background music
SoundManager.GetInstance().PlaySFXClip(clip);           // Play the SFX. SoundManager will create an audiosource and play your SFX. Maximum 8 sources can be played all at once.
```

### Handling the clock
```Csharp
public float timeLimit;
public TimerClock timerClock;     // Assign in inspector or use the following code
```
```Csharp
private TimerClock timerClock;
timerClock = TimerClock.GetInstance(); // Use in Start() or PregameSetup()
```
Functions you can use that are mostly self-explanatory.
```Csharp
timerClock.SetTimeLimit(timeLimit);
timerClock.StartTimer();
timerClock.StopTimer();
timerClock.TimeRemaining();
timerClock.AddTime();
timerClock.allowTimeNotification = true;  // A time out notification pops up informing the user.
```

## Notes
1. Brainbow Game Manager is the most recent well documented example of a manager. Please refer to it when making a manager script.

_Written by Colby Tang_