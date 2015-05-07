The Potion class calls generatePotion upon creation. 


## generatePotion(){}
Generates one of types of potions: restore 50% (medium) or 100% health (greater)

## Notes: 
The amount potions heal is determined when they are created - meaning that if the player's total health raises before he drinks the potion, it will heal less than intended. 
The potions can also raise a player to more than max health, since it is not capped. 