# Competition Field
The competition field consists of a rectangular area, which represents a building, split into several different rooms by walls and connected by doors. Within this space, three of the rooms which are on the outside of the building contain bases representing access points into the building; the two robots start in one of these each (not the same one). Within the rooms, there are a number of humans for the robots to collect and return to the bases as well as obstacles that must be navigated or avoided.

## Random Generation
How the rooms are structured as well as the doors and the bases is randomly generated.

The rooms are produced by a Binary Space Partitioning algorithm (similar to here: http://www.roguebasin.com/index.php?title=Basic_BSP_Dungeon_generation but without corridors) which repeatedly splits the areas in half to produce a tree. Then the doors are randomly added to adjoin two sibling rooms; at least one door will be added between siblings but it could be more if another wall bisects the one between the siblings meaning that it would lead somewhere different.

Three random leaf rooms which are on one of the outside walls are selected. These will always originate from a different quadrant of the rooms, meaning that they will always be leaves from a different one of the four rooms produced after the second split.

Two of the bases will then be selected as a starting point for the two robots.

A random set of obstacles will then be added to the world (of random size) alongside a number of humans. These are not given initial positions but rather are placed into the field when the game is loaded. This means that every time a competition is run the humans and obstacles will be in different locations.

## Random Placement
Humans obstacles and activities are placed as the simulation begins not by the field generator.

As the humans, obstacles and activities are placed randomly, care has to be taken to ensure they are not inside each other or any of the walls.

Hence when each object is added a position is generated for it then a series of checks take place for each of the walls, bases and previously placed objects. If it is found that the item being placed will intersect with something the generated position is rejected and the process repeats until a valid place is found.

In order to reduce the reject rate and limit generation time as much as possible the larger obstacles are placed first before the humans.