# Competition Field
The competition field consists of a rectangular area, which represents a building, split into several different rooms by walls and connected by doors. Within this space, three of the rooms which are on the outside of the building contain bases representing access points into the building; the two robots start in one of these each (not the same one). Within the rooms, there are a number of humans for the robots to collect and return to the bases as well as obstacles that must be navigated or avoided.

## Random Generation
How the rooms are structured as well as the doors and the bases is randomly generated.

The rooms are produced by a Binary Space Partitioning algorithm (similar to here: http://www.roguebasin.com/index.php?title=Basic_BSP_Dungeon_generation but without corridors) which repeatedly splits the areas in half to produce a tree. Then the doors are randomly added to adjoin two sibling rooms; at least one door will be added between siblings but it could be more if another wall bisects the one between the siblings meaning that it would lead somewhere different.

Three random leaf rooms which are on one of the outside walls are selected. These will always originate from a different quadrant of the rooms, meaning that they will always be leaves from a different one of the four rooms produced after the second split.

Each of the rooms is then identified by an id number and a maximum and minimum point representing the shape of the room. As the doors are added the room on either side of the door is checked and stored; this allows an adjacency table for the rooms to be constructed for use later.

Two of the bases will then be selected as a starting point for the two robots.

Activities, consisting of a combination of pads and cubes, are then generated according to the user's selection. The position of these objects is not selected at this time.

A random set of obstacles will then be added to the world (of random size) alongside a number of humans. These are not given initial positions but rather are placed into the field when the game is loaded. This means that every time a competition is run the humans and obstacles will be in different locations.

## Random Placement
Humans obstacles and activities are placed as the simulation begins not by the field generator.

As the humans, obstacles and activities are placed randomly, care has to be taken to ensure they are not inside each other or any of the walls.

Hence when each object is added a position is generated for it that is within one of the room boundary pairs, this ensures it is not inside a wall, then the object's radius is used to prevent intersection with other placed objects. If it is found that the item being placed will intersect with something the generated position is rejected and the process repeats until a valid place is found; there is, however, a limit on the number of times a rejection can occur before it moves on and ignores an object in order to prevent large objects halting the program.

In order to reduce the reject rate and limit generation time as much as possible the activities are placed first (to ensure they are placed) followed by obstacles and then lastly the humans.

When an activity is being placed, the different parts of the activity may not be placed in the same room as one another in order to prevent some activities being in a practically solved state at the beginning.

## Relocation
When the relocate button is pressed a new random position is selected for the robot. This is done by generating a random position within an adjacent room to the one the robot is currently in.

A random adjacent room is first identified using the adjacency table that is built from the data added to the doors at the map's creation. This room will not contain the other robot, and if no valid room can be selected this way (e.g. if the robot being relocated is in a dead end room and the other robot is in the only adjacent room) then a random other room will be selected instead.

Random positions are then selected within the target room and checked to see if the robot would be intersecting anything. If it is not then the robot is placed there, otherwise the process repeats several times for the same room before picking another room randomly.