Here's the order of everything in the assembled ROM: 

**[$000000-$000272] - Initialization and header**

1. [Vector initialization](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/init_Vectors.X68)

2. [Header](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/init_Header.X68) 

3. [Genesis initialization](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/init_MDInit.X68) 

**[$000273-$0FFFFF] - Program and data**

1. New game

2. Main game loop

3. VBlank handling

4. [Subroutines](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_Subroutines.X68)

5. [Action script](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/actionscript/ActionScript.X68)

6. [Echo sound engine](https://github.com/sikthehedgehog/Echo)

7. Initialization data

8. [Palettes](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_Palettes.X68)

9. [Patterns](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_Patterns.X68)

10. [Scenes](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_Scenes.X68)

11. [Scene item lists](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/data_SceneItemLists.X68)

12. [Collision maps](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_CollisionMaps.X68)

13. [Sprite definitions](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/data_SpriteDefinitions.X68)

14. [Character definitions](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/data_CharacterDefinitions.X68)

15. [Sprite movement patterns](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/data_SpriteMovementPatterns.X68)

16. [Scripted events](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/data_ScriptedEvents.X68)

17. [Scene lookup table](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/table_SceneDefinitions.X68)

18. [Text lookup table](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/table_Text.X68)

19. [Action lookup table](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/table_Actions.X68)

**[$100000-$3FE791] - Resources**

1. [Strings](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/strings_en-us.X68)

2. [Background music](https://github.com/huguesjohnson/RetailClerk89/tree/master/src/music)

3. [Tiles](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/inc_Tiles.X68)

**[$3FE792-$3FFFFF] - Instruments**

The effective limit on Genesis ROM size is $3FFFFF and this project is setup to build a ROM that size. This results in a lot of empty space in the ROM, consider it reserved space for future resources.