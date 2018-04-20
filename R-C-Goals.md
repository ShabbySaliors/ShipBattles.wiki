- Fix the bug in high scores which doesn't let you use spaces (confirm the bug)
- Improve the end of game animation
  - Perhaps make a method which gets called that stops the game and then makes some more images appear on the screen, such as an explosion symbol with a GAME OVER in the middle of it. 
- Give the player multiple Lives
- Make collisions do something if they happen with an asteroid or life. 
- Get the images to face in the direction of movement
- Make the difficulty level buttons work
- Get Words on the help screen which tell the player how to play the game.
  - Include cheat mode, save load shortcuts, . . . everything possible to do in the game.
- Get an infinitely scrolling world
- Have the state of the game be displayed on the sideline in a stack panel.
  - Number of lives
  - Time of the level
  - Number of Points
  - What level you're on
  - A Text box for updating the play of random info
     - for example, we could scratch the extra window that pops up when the game is over and just hast some giant text tell the player that the game is over. 
     - Have it indicate when the game is paused. 
     - We should also have this text box indicate when the player is in cheat mode
- Make Enter pause the game and restart it.
- Make Ctrl + S save.

### Distribution of work
| Ranta | Metzger | England | 
| ------ | ------ | --------- | 
| Save & Load | High Scores (Fix Bug) |  Make collisions do something if they happen with an asteroid or life |
| | Stack Panel On the side of the game | Make Multiples Lives |
| Sound Effects|  |End of Game animation | 
| Revise Help Screen | | Infinite World | 
| | | Make Enter pause the game and restart |
| | | Make Ctrl + S save | 
| | | Make the difficulty level buttons work | 
| | | | 
| | | | 

### Strategy
Here are the restrictions for the time between the final release and our release candidate. "After the Release Candidate deadline, any features that are not complete must be removed from the code base, so carefully prioritize your work to ensure that core functionality is in place. Only bug fixing, visual polishing, and code commenting/cleanup are allowed for the Final Release." 

The goal is, Sirs, to get as many as possible features "complete" before this deadline and then we'll have another two days for debugging. **What we produce can have bugs."" But we must produce as much as we can so we have a lot of material to work with between the RC and the FR.