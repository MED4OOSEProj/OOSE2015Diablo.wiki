The MapBlock class is used to recursively fill in a 2d array that can be used for the tilebased map. 

## generateMapBlock(){}
Makes blocks of 3x3 size with 1, 2, 3 or 4 openings. 
Places a block next to all the openings, unless it is outside of the map, or there is already a block. 
This function is recursive and will randomly fill out part of the map with walkable spaces and tunnels. 
The new blocks will always leave a way open to the block that came before them. 