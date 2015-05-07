Welcome to the OOSE2015Diablo wiki!

We (Johannes Hartby and Anders Damkjær Nielsen) have attempted to recreate parts of Diablo (1), the action roleplaying hack and slash game. Below is a list of features in the original game, and following is a list of the features we sought to implement (and implemented). 
The features not fully implemented might have been so, had we been three people throughout the project. Our third man left before the work got started for real. 
On the rest of the wiki you can find short descriptions of our classes and their methods, and under issues you can find the issues that still persist (non of them gamebreaking). Our UML diagram has its own page, with a picture and a few changes listed under it. 


### Original Features: 
* Different classes (warrior, rogue, sorcerer)
* The ability to acquire and sell items  
* Learn spells
* Interact with NPCs
* Defeat enemies
* Random dungeons / levels
* Random items

### Implementations:
* A playable character (the warrior)
* Animations for standing still, moving and attacking based on the direction of facing. 
* Attacking and killing enemies (complete with death animation and leaving behind a corpse)
* Dying when the health "ball" is emptied. (Complete with death animation etc.)
* Player enhancing stats (are implemented, but without leveling up and items, they cannot be impacted in game)
* Randomly generated maps of various size.
* Enemies spawn upon map generation, based on map size.
* Enemy roaming (moving randomly) creating a sense of life in the world. 
* Enemies attack the player when he gets close and will hunt him through the map. 
* Implemented slick2d's pathfinding on enemies, making simple AI. 
* Randomly generated items (though not accessible in game) 
* Levels that when cleared advances the player to next level (Randomly generated).
* A main menu when the user enters the game, and a game screen for playing the game. 
* A character sheet and inventory, which can be opened during game (even if stats and items were not fully implemented)
* Winning the game once a certain amount of levels have been cleared (similar to quests in the original game)