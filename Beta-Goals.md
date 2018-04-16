## Implementations of the Beta.

- Make the High Scores Actually Work
- Make the scoring include time like it was supposed to
- Improve the end of game animation (not me?)
- Make it so that if you press a button it will put you into cheat mode. (Let the button be "C" for cheat? This shouldn't be very hard. Just make the player invincible, or give him infinite lives.)
- Give the player multiple Lives
- Make collisions do something if they happen with an asteroid or life. 
- Get a better GUI for the life
- Get a getter GUI for the Base
- Get the white off of the images (not me?)
- Get the images to face in the direction of movement (not me?)
- Ask Ranta what the difficulty levels are suppose to represent.
- Get Words on the help screen which tell the player how to play the game.
- Get an infinitely scrolling world
- Have the state of the game be displayed on the sideline in a stack panel. (not me?)
- Get a good graphic for the bullets
- Make it so that the bullets get deleted after they go a certain distance. 
- Make an infinite world
- Make it so that objects don't spawn on each other. 
- 

Questions:
- What will happened graphically when the Game ends? -- Let the stack panel handle this. 
- What button should be press to save? 
- Should happened between the levels?

"P" for pause and save

| Ranta | Metzger | England | 
| ------ | ------ | --------- | 
| Save & Load | High Scores | Make Levels |
| Getter Graphics | Stack Panel On the side of the game | Make Multiples Lives |
| Sound Effects| Username Window | Limit the Distance of the Bullets | 
| Revise Help Screen | End of Game animation  | Infinite World | 
| | | Make sure that objects don't spawn on each other |
| | | Cheat Mode | 
| | | Make the Scoring word Correctly | 
| | | Bullet's Die when they hit something | 
| | | Enemy Ships cannot fly over their bases | 
  
  
  
#1 Limit the distance of the bullets  
#2 Make Levels  
#3 Make Multiple Lives  
#4 Make Scoring world correctly  
#5 Make the Bullet's Die when they hit something  
#6 Make sure objects don't spawn on each other  
#7 Make collisions work with Asteroids  
#8 Make the Enemy Ship not be able to fly over their bases  
#9 Make the Infinite World // items wandering off the screen will be fixed here. 


|Stuff | ME|
| -----------------| --------|
| Difficulty Levels | To Do |
| Sound Effects | To Do |
| Cheat mode | To Do |
| Help screen | To Do |
| Game save/load | To Do |
| Game timer | To Do |
| High Score Screen | To Do |
| Real-time gameplay: allow the player to interact with the game in real-time, live gameplay | Done |
| Wandering obstacles that the player can crash into/must try to avoid | To Do |
| Basic keyboard only controls | Done |

## How the level timer might work
I need to make sure that when the game is reloaded, the time will still be the same. 

Could have a class called LevelTimer which has an initial time and a current time. Then it could that the difference between the two be displayed. Then you could have the load method handle the time between the saved game's starting time and the current time. There would be some math, but it would all be in the same place. 