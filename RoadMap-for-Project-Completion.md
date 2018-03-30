The first step to making a road map is listing all of the tasks which must get done. Then one should check them for necessary sequences (you must make the batter before you fry the pancakes) to find patterns for a schedule of some sort. The next step is organizing the tasks into two dimension plot where each point is a task completion. The two dimensions of such a plot are time and people. We must make sure that this last step meets all the deadlines along the way.  
  
Tasks:  
- Make the model
- Make a save/laod serializer
- Make a high score screen
- Make a help and title screen
- Get all the graphics for the GUI
- Put the GUI togather

Task sequences:  
Much of what is done will be fine to do along side everything else. However, there are key peices which must get done early. The model must get done before the GUI. And the GUI will take a lot of time. Therefore, every piece of the GUI shich does not need to code should be under construction while the model is still being developed. I am thinking of finding good graphics and sound effects. Also, we can design the general outline of the GUI framework with the title screen and help screen and such before the model is finished. In theory, everything about the GUI can be developed before the model is complete up to where the actuall game starts. 

Initial plan:
- Person 1 starts working on the model stuff immediately and gets some empty classes and such in before Monday. He keeps working on the the model intensively for the rest of the week intill it is spotless.
- Person 2 works on the the GUI colleting images and designing the first couple screens. At this point, he does not need to make all the screens supper pretty. We just need to have a functional GUI of the game by next Monday. He could leave out the stackpanal on the side for the levels and lives and such. The only thing which we absolutely need by next Monday is a working game with a title screen. 
- Person 3 works on the getting the high scores set up. He will mostly be serializing stuff into a text document and figuring out how to give the GUI access to that. He may need to collaborate wich Person 2 in order to actually get the high score screen active. 

Most of what is outlined above should be done by next Friday! 

For the alpha version, we need to start incorporating some actual gameplay. Therefore, the GUI must be gameplay funcional to some degree for the Monday after next Friday. 

## Alpha version
- A title screen with a button to go to the main game. 
- A main game screen with a convas in the middle. The points should be displayed at the edge on a stackpanel along with the number of lives and the time. 
- There will at least be bases which shoot, and an ship for the player to control. The player will be able to complete the mission, and then the game will end. I.e. no levels for the Alpha version. 
- There will be high score functionality. And a screen however ugly shall display them when selected from the title screen. 
- Since there is a high score system in place, the title screen should request a name when the play button is selcted. The scores will be displayed by name. 
- The model will include logic of the model will include infinite world capabilites. This will affect slightly how the GUI designer makes the live action happen. 
- The model will be mostly developed. It will included all the objects which are needed in the gameplay with the correct logic. Level logic will also be included. But in this version, it will be ignored by the GUI. 
- Infinite world
- Save/Load
  
Getting it done:
- Person 1, who works on the model should spend a lot of time over the week end developing the initial classes so that the game is functional from a model perspective by Monday. The reason this needs to be completed so soon is because the person 2 who works on the GUI must be given the material to work with so he can start. For the rest of the week, person 1 will work on the Model further trying add all the objects beyond the player's spaceship and the bases (which where done by Monday) and making the Save/Load serialization. He will assist the person 2 with any help he needs in incorporatin the model into a GUi.
- Person 2 can start setting up the GUI over the weekend. He could make a title screen and help screen. He can create empty event handlers for the WASD keys and such. But most of this work will start on Monday when he begins to use implement the actual game model into the GUI. He will work on this for the rest of the week. 
- Person 3 will start over the weekend on the Highscores serialization. As soon as person 2 has the title screen set up with a High-scores button, he will notify person 3 and let him know that the GUi is ready for him. Then player 3 will figure out what needs to be in the model to make the high scores work. He will add the necessary code in a method in the model which shall be call at the end of every game and updates to the highscores txt file. 

## Beta Version 
- Infinite levels
- Cheat Mode
- Extra Lives with floating repair kits
- Astroids
- Pretty Title page, Help page, and High scores page
- 


## From Meeting
- Ranta = Player 2, Jeremiah = Player 1, Zach = Player 3
- Zachary will do the help screens, high score screens and the Title screen. 

