EDITED: Change to fixed issues and then describe some of the issues we faced. Add these to the issue list. 
# Solved Issues

## Enemies stuck
Enemies sometimes "roam" halfway into the same square getting stuck. We have implemented so they will move away from each other, as long as the player is not standing nearby. 
This is not a perfect solution, but the player could originally not interact with them once they got stuck, but this stops the player from being stuck in a level. 


## Ineffective way of saving the images
We save all the images for every character instead of referencing the same images. This of course takes up a lot more space than necessary. 


## Switched X and Y 
gridTerrain_IDs (in GameLevel) is made with y,x instead of x,y. Because it happened early and would require so much change in the code when we noticed it, we instead decided to make any further code use y,x as well. 

## Attack in wrong direction
Sometimes the enemies don't turn before attacking. They will still deal damage, but it will look awkward.