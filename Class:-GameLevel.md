The GameLevel class includes methods for pathfinding and map generation. 

## getPath(){}
Finds a path from a to b and returns it. 

## createRandomMap(){}
Defines the size of the map, reset the checklist and fills the map with blocking tiles, so it can call the recursive MapBlock to fill out the 2d tilebased array.

## createEnemies(){}
Checks all open tiles in the map and place an enemy in every tenth tile. 

## collidingObject(){}
Checks for colliding objects and return them. 

## blocked(){}
Checks if the path ahead is block. 

## blockedChar(){}
Sets the character as blocked.
