# Project Description
"Ship Battles" is a science-fiction themed top-down shooting game. "Top-down" means that the player will view the gaming world of Ship Battles from a directly overhead perspective. The player will control a ship on screen which can be used to explore the game world and attempt to destroy enemy ships and bases in order to progress to higher levels. 

## Story
You are Frontier Fighter for the United Space Defense Alliance (USDA). Your job is to protect the frontier colonies from the ever-present threat of hostile aliens who are bent on destroying all the USDA has worked so hard to build. The best defense is an aggressive offense, and you are that offense. You must single-handedly destroy enemy bases in nearby quadrants and keep safe all those who are under the protection of the USDA. 

## Game Overview
The player will start the game on the main screen where there will be options to start a new game, select a difficulty level, load a previously saved game, read the "Help" section (instructions on how to play the game), or look at the credits in the "About" section. The "Start" button will allow the player to start a new game with the difficulty he or she selected at the bottom of the screen ("Easy" is the default difficulty setting).

The game screen will be centered on the player's simulated space ship which will be controlled using the WASD keys for movement and SPACEBAR for attacks. 'Q' will be used to pause/unpause the game while simultaneously saving the current state of the game. Movement can go in 8 distinct directions by pressing 'W' to go left, 'A' to go left, 'S' to go down, 'D' to go right, or by pressing adjacent directions to move diagonally. Enemy ships will attempt to attack and destroy the player's ship before the player can destroy the enemy bases. The player wins once they have destroyed all enemy bases in a level.

## Game Objects
| Object | Description |
|--------|-------------|
| Bases | Large stationary space constructions. The point of the game is to destroy these.|
| AI Spaceships | Moving spaceships which shoot at the players ship |
| Repair Kits | Floating canisters in space which contain an extra life for you if you can get to them |
| Asteroids | Floating rocks which can take a destroy the player's ship if it contacts them |
| The player's ship | A ship which the player of the game controls to accomplish his mission |
| Bullets | Objects which are shot from the player's ship and AI ships | 

## Game Events
- Game Start
  - When the game starts, all these objects are randomly placed on the screen.
     - 5 AIships
     - 3 Bases
     - 4 Asteroids
     - 2 Repair Kits
  - The player is in cheat mode (i.e. indestructible) for the first 3 seconds.
- Level up
  - When all the bases are destroyed the next level begins
  - For each successive level, one more object or each type (e.g. AIship) is loaded into the game. So at level 3, the game would start with 7 AIships
  - When each level begins, the player has three seconds where he cannot be destroyed. This is to allow him to get out of the way of any Asteroids which spawn very near him. 
  - The number of lives, or hit points, for the player if reset at the beginning of each level.
  - The timer is restarted at the beginning of each level.
- Game Over
  - If the PlayerShip gets destroyed, the game is over. 
  - The screen pauses at the last instant the game was live.
- Get an Extra HitPoint
  - If the player collides with the RepairKit, then the player's ship takes the repair kit and ups its hit-points by one. Then when the player is hit, he does not automatically die. He merely looses one of his hit-points.  

## Destructions
- Base
  - Each time a bullet hits the base, the size of the base decreases by 4.
  - Once it reaches 0 the base is destroyed (it starts at 40).
- RepairKit
  - If a bullet hits the repair kit, then it is destroyed.
  - If the PlayerShip collides with the RepairKit, then the kit is absorbed and therefore destroyed. 
- Asteroid 
  - The only way to asteroids to be destroyed is for them to run into the PlayerShip. And then it's life for life.
- PlayerShip
  - When the ship collides with a bullet, it looses a hit point. 
  - If it collides with an asteroid, a hit point is lost and the asteroid is destroyed. 
  - When the player looses all his hit points, the Playership is destroyed and the game is over.
- AIShip
  - Asteroids DO NOT destroy AIships. They are allowed to pass over each without any affects.
  - AIShips are destroyed whenever they are hit by friendly or unfriendly fire. 
- PLayerBullet and normal Bullet
  - Destroyed upon impact
## Movement Logic
AIShip
- A random number chooses the next action that the AIShip will perform each iteration of the game.
- 90% of the time the AIShip will move
- 5% of the time the AIShip shoot
- 5% of the time the AIShip will turn. It finds the relative direction of the PlayerShip and pionts in that direction.
- With a speed of 1, the AIShip moves two graph units every iteration of the game. 

Asteroid
- A random number chooses the next action that the Asteroid will perform each iteration of the game.
- 95% of the time, the Asteroid moves in the direction of its current trajectory.
- 5% of the time, the Asteroid turns and points in a randomly generated direction
- Speed of 1. Only moves one graph unit every iteration of the game.

RepaitKit 
- Identical movement to the Asteroid

Base
- No movement, no actions

PlayerShip
- Controlled by the WASD keys and the Spacebar
- 'W' moves the ship upward
- 'A' moves the ship leftward 
- 'S' moves the ship downward
- 'D' moves the ship rightward
- A combination of those keys moves the ship in the combined direction (some diagonal). 
- Spacebar shoots in the last/current direction of movement.
- With a speed of 3, the player ship moves thrice the speed of the AIShips. And 150% of their bullet's speed. So you can outrun the enemies shots!

Bullets
- With a speed of 2, these objects cannot be run into by their shooters (AIShips) nor can they catch up with the player's ship. However, there are enough of them coming from various directions so that the PlayerShip still gets hit occasionally.

PlayerBullets
- With a speed of 5, these objects can catch up with anything!

## Points
1 point 
- A base being hit whether by friendly fire or not. Each base in total is worth 10 points
- An AIShip's destruction

3 points
- for each extra hit point at the end of a level

Varied points
- At the end of each level 1000 / number-of-seconds-the-level-took-to-complete is added to the score

## Special Modes
- To enter cheat mode, press 'C'. In this mode, the PlayerShip is indestructible
- To save/pause the game, press 'Q'. To continue after pausing press 'Q' again. Or you could exit the game and come back later. To start where you left off, select 'Load' from the main menu. 
***


## Video of Game

[![Video](https://img.youtube.com/vi/tTCfbAWbhs8/0.jpg)](https://www.youtube.com/watch?v=tTCfbAWbhs8)

# Technical Aspects
- Platform: Windows 10
- Tools: GUI interface built using C#
- Resolution: 1440x900

# Features

## C-level
- Game is inherently live: see B-level
## B-Level
- Title Screen 
- About Screen 
- Scoring 
- Difficulty Levels 
- Sound Effects 
- Cheat mode   
- Help screen  
- Game save/load 
- Game timer   
- High Score Screen 
- Real-time gameplay: allow the player to interact with the game in real-time, live gameplay 
- Wandering obstacles that the player can crash into/must try to avoid 
- Basic keyboard only controls
## A-Level
- "Edgeless" world map: allow the player to move in any direction without crashing into an edge, but instead wrap the world so that the player can continue moving in one direction ad infinitum.
## Bonus
- Unlimited Levels
- Have different graphics scenery randomly selected for each level  **--- Not Done**
## Extra
- Ship points in direction of movement
- Indestructibility for the first few seconds of each level

