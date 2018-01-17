# Basic Overview
- **Class**: GameManager
- **Derivatives**: Monobehaviour
- **Singleton, DontDestroyOnLoad**
## Purpose
- To store game data and give consistent global functionalities that all mini games can use.

## Functions
1. Set and retrieve current level for a minigame
2. Set and retrieve current stars for a minigame
3. Set and retrieve tutorial status for a minigame
4. Unlock a sticker for the current minigame
5. Set and retrieve chosen monster.
6. Displays the signup intro when the player first launches the game
7. Create a countdown

## Data
1. Levels for each game
2. Stars for each game
3. Stickers player has earned
4. Stickers player has placed in the book
5. Type of monster chosen by player
6. Keeps track of number of games played

# Notes
- When referencing Game Manager through GetInstance(), try to not put this in a class's Awake function as GameManager.GetInstance() may be null until it completes its awake function.