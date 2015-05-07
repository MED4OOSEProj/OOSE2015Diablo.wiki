The Character class holds the actions available to enemies and the player. These include dying, attacking, pathfinding and moving. 

## kill(){}
Kills a character, leaving an immovable object in its place. 

## setAction(){}
Sets a characters action if the character is not already doing that action. 

## setDirection(){}
Sets a direction a character is facing. 

## Move(){}
Moves the character along the decided path, unless impossible: choose new path. 

## startAttack(){}
Makes the character play attack animation and deal damage to target. 

## attackMove(){} 
Moves the character to another character, attacks after colliding. 

## calculateScreenPos(){}
Calculates the "camera" or screen position to make it follow the player. 

## moveTo(){}
Makes the path for the character to follow. 

## getCurrentAnimation(){}
Sets the correct animation to a characters current action. 
 