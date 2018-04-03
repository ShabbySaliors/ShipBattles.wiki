![](https://github.com/ShabbySaliors/ShipBattles/blob/master/Images/classDiagram.png?raw=true)

## All World Objects
- Loc, a property of type Location which contains the coordiantes for the object
- Speed, a property with double value which stores the speed at which the ship shall sail
- Direct, a variable of type Direction which stores the direction of travel for the object in terms of Up and Right componets of motion. 
- Serializable(), a method which takes the infromation from the object and packeges it up in a string
- Deserializable(), a method which take the serialized string and updates the object with the contained informaion
- UpdatePosition(), a method which moves the object in its poper Direction and its set Speed. The corredinate Locations are updated in the process.

## Location
- X, a Property which gets and sets the x coordinate of the object in realtionship to a certain point on plain.
- Y, a Property which gets and sets the y coordinate.

## Direction 
- Up, a Property which stores the vertical component of the direction vector
- Right, a Property which stores the horizontal component of the direction vecotr.

## GameWorld
- Objects, a list of all the WorldObjects which are in the World. 
- Width, A Property which gets and sets the width of the world.
- Height, a Property which gest and sets the Height of the world.
- Playership, a Property which contains a reference to the player's ship object.

## Controller
- Username, a string which stores the name which the player types in for himself. 
- World, a Property which references a GameWorld object.
- level, a variable which starts at zero and reprisents the number of levels which the player has passed.
- rand, just a random number generating variable which is very convinent as a "global" varaible within the class.
- AIShipSpeed, a variable which ranges form 0 to 2 which indicates the speed of the ships.
- PLayerSpeed, a variable which stores the player's speed.
- LoadWorld, a method which starts the first level will objects and bases to destroy.
- Save(), a method which writes all the necesary information into a txt file to make reload possible.
- Load(), a methoc which deserializes every string within the saveing txt file and creates a world out of it.
- MakeRandDirection(), a method which returns a randomly generated direction which has valid attributes.
- MakeRandLocation(), a method which returns a randomly generated Location within the map of the World


