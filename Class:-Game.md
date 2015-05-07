The Game class includes the main, update and render methods. It also includes to methods used for interacting with the game.  

## main(){}
Initializes the AppGameContainer. 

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
Adds buttons and images to main menu, and sets menu_Id = 0, which means the render draws the main menu. 

## goToGame(){}
Adds buttons (inventory, map, menu) and sets menu_Id = 2, which means that the player is in game. 

## mouseMoved(){}
Saves the position of the mouse. 

## mousePressed(){}
Checks for a variety of different click-able objects, under the mouse position, when the mouse is clicked. If an object is found, it takes actions accordingly. 

## buttonClicked(){}
Is called when the user clicks on a button. Effect varies accordingly. 

## keyPressed(){}
Is called when the user press one of several keys: 
c : open character sheet
i : open inventory
esc : go to menu

## changeMap(){}
This method creates a new GameLevel (on top of the old one), adds the player the new level (center position rounded down) and creates enemies, with the createEnemies() method. 
