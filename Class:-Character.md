Character.java

## kill(){}
Kills a character, leaving an immovable object in it's place. 

## setAction(){}
Sets a characters action if the character is not already doing that action. 

## setDirection(){}
Sets a direction a character is facing. 

## setMove(){}
Sets the path for the character to move. If it collides with the attackTarget it causes the character to startAttack()

## startAttack(){}
Makes the character play attack animation and deal damage to target. 

## attackMove(){} 
Moves the character to another character, attacks after colliding. 

## calculateScreenPos(){}
Calculates the "camera" or screen position to make it follow the player. 

## moveTo(){}
Moves the character along the decided path, unless impossible: choose new path. 

## isThereAPathTo(){}
Checks if there is a path to selected target. 

## getCurrentAnimation(){}
Sets the correct animation to a characters current action. 
 