I realized I officially made the project structure too complex when I started trying to add new NPCs to each location. There are 8 steps involved in this mess.

1) Create the actual tiles. Due to how the tiles are loaded into the VPD and turned into a sprite, each 16x32 tile is mapped like:

`0  4`

`1  5`

`2  6`

`3  7`

This code is hard-wired to having all the characters be 16x32. Supporting other sprite sizes is not impossible but also not zero effort. The sprite frames need to be ordered like:

1. Down frame 0,1,2
1. Up frame 0,1,2
1. Left frame 0,1,2[data_CharacterDefinitions](https://github.com/huguesjohnson/RetailClerk89/tree/master/src)
1. Right frame 0,1.2

This code is also hard-wired to 3 frames per direction. Same disclaimer as above.

2) Add a reference to the new tiles in [inc_tiles](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_Tiles.X68)

3) Update the scene definition for the scene this NPC will appear in. Sometimes this is optional. 

4) Update [InitNPCLocations](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/init_NewGame.X68) to place this NPC in a scene. This is optional if the NPC doesn't appear in any scene at the start of the game. 

5) Add a new entry to [data_CharacterDefinitions](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/data_CharacterDefinitions.X68)

6) Add a new entry to [table_Text](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/table_Text.X68) to map the NPC name to a string

7) Add the actual string to the [strings file](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/strings_en-us.X68)

8) Add a new entry in [const_ObjectIDs](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/const_ObjectIDs.X68)
