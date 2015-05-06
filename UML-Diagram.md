![](https://cloud.githubusercontent.com/assets/11420870/6785419/b593667c-d185-11e4-8d6b-5494003ee82a.png)

https://cloud.githubusercontent.com/assets/11420870/6785419/b593667c-d185-11e4-8d6b-5494003ee82a.png

Remove Gold
Add Jewelry (placed similarly to Weapon and Armor)
* int attribute_strength; 
* int attribute_dexterity; 
* int attribute_vitality; 
* int attribute_damage_reduction; 
* int attribute_location;

Also add MapBlock also connect to GameLevel
* Random rnd = new Random();
* boolean topLeft = rnd.nextBoolean(); 
* boolean topRight = rnd.nextBoolean();
* boolean bottomLeft = rnd.nextBoolean();
* boolean bottomRight = rnd.nextBoolean();
* int xCenter, yCenter;
(TerrainTypes, EquipmentTypes, Button and Vector2 not connected to anything)