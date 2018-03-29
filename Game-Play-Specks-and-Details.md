How will the different **levels** work? Let's just say that there will be an unlimited number of levels. This means that the some global varaibles within the model will be system matically updated as each level tanspires. Here is a list which I think is pretty exhaustive:
- Number of bases (+1 each level)
- Number of enemy ships (+2 each level)
- Number of asteroids ( +3 each level)
- Number of floating lives and power-ups. (+2 each level)
- Size of the game board (+500 pixels in each direction each level)
- Time for enemy ships to reload ( * 0.8 each level)
  
How will **Cheat Mode** work? There are several ways which we could do the cheat mode. In picking from these various ways, we need to keep in mind the purpose of the cheat mode: testing. Therefore, to design a good cheat mode, we must first start with a list of features which may be difficult to check without a cheat mode:
- Getting to a high level to see if it's actually possible. 
- Checking you do in fact progress to the next level when all the bases are destroyed.
- That your high score gets properly posted an updated.  

I think that the best way to deal with these is to *make the player invincible.*
  
  
The **mouse control** is problematic because it seems impractible. I think that I would almost rather just turn it off if I were playing the game. Would someone really want to concentrate on controling the gun diretion, their direction of travel, and their shooting all at the same time? I don't think so. The mouse control is fancy, but not very useful. **Infinite levels** would make a good replacement. Another possible replacement would be **Random Placement of Bases**, yet insuring that they do not overlap at all. This is probably trickier than it sounds. 
  
  
How will **shooting** work? There will be one shot which leaves the front of the gun when the space bar is hit. Later on in the game, we may create powerups which can modify shooting to a spray when the space bar is held down or perhaps so the gun fires in both directions. 
  
  
How will **Destruction** work for the various objects?
- Astroids
  - Indestructible
- Enemy ships
  - After one shot they are destroyed
- Bases
  - After 10 hits they are detsroyed. There will not have any "weak spots" because we need to keep our game simple
- Powerups/Extra Lives
  - Indestructible
- Your ship
  - You start off each level with one extra life.
  - You must get shot three times before you move to your next life. 
  
  
Will **Bases shoot**? Yes, the bases will shoot. Otherwise they would be indefensible. We will start off with them just shooting randomly in random directions with really slow bullets. 