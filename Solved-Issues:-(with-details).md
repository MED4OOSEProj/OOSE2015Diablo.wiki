# Solved Issues

## Corpses on top of each other flicker


## Enemy and player spawning on wall tiles
Because we switched x and y, characters sometimes spawned on wall tiles. The player was set to always spawn in the center of the first block (which is always an open tile with one or more exits). 
The enemies were set to spawn only in open tiles.  