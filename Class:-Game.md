Game.java

## init(){}
Initializes: 
windowWidth, windowHeight, player, terrainTypes (as 1s and 0s. 0s are walkable, 1s are not.), buttons and images for GUI, GameLevels. 
Includes out-commented code for testing the random item generation. 
Calls goToMainMenu()

## update(){}
Runs through gameObjects<>, cause enemies to "roam", or sets the "dying" and "dead" state. 
Toggles what animation should run. 
If all enemies are dead, calls changeMap()

## render(){}
Checks if the user is in the main menu or in game.
Draws everything currently visible (player, tiles, enemies, images, hovered objects etc.)

## isObjectHovered(){}
Checks if the mouse position is over an object. 

## goToMainMenu(){}
Adds buttons and images to main menu. 

## goToGame(){}
Adds buttons (inventory, map, menu) and sets menu_Id = 2, which means that the player is in game. 

## main(){}


## mouseMoved(){}


## mousePressed(){}


## buttonClicked(){}


## keyPressed(){}


## changeMap(){}
This method creates a new GameLevel (on top of the old one), adds the player the new level (center position rounded down) and creates enemies, with the createEnemies() method. 
