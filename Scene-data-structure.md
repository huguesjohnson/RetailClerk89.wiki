The scene data structure is used to draw locations and intro/transition screens. See the [scenes directory](https://github.com/huguesjohnson/RetailClerk89/tree/master/src/scenes) for examples.

The first entry is a word with the scene ID:

`dc.w	SCENE_ID_WHATEVER`

Next is a section to list all the tiles that need to be loaded into the scene. The first entry is a word that sets the number of tilesets to load. This is base 0 so and entry of 0 means "one tileset".

Example:

`dc.w	$0004	; this will look for 5 tilesets`

This is followed by a list of tilesets to load. These will be loaded into the VPD starting at the address defined by the constant `SCENE_VDP`. Addresses are longs. 

Example:

`dc.l	TileStart ; start address of tileset`

`dc.l	TileEnd ; end address of tileset`

The next section defines the number of palettes to load and the start address of the first palette in that set. This doesn't work like the tileset definitions and should be refactored. The definition contains a word that sets the number of palettes to load followed by a long value with the address of the first palette in that set.

Example:

`dc.w	$0004 ; load four palettes`

`dc.l	SceneXXPalettes	; start of first palette to load`

The next section defines the scenery, or "stuff to draw" in more obvious terms. Like tilesets it starts with a base 0 word that defines how many objects there are to draw.

Example:

`dc.w	$0004	; this will draw 5 pieces of scenery `

This is followed by a list of scenery items which contain: address of [pattern](https://github.com/huguesjohnson/RetailClerk89/tree/master/src/patterns) definition to load, the base VDP tile, how many times to repeat the pattern, and initial drawing location.

Example:

`dc.l	PatternName	; location of pattern to load`

`;	%pccvhnnnnnnnnnnn`

`dc.w	%0000000000010101	; base tile`

`dc.w	$0006	; repeat 7 times`

`dc.l	VDP_VRAM_WRITE_A+$00800000+$004E0000	; initial drawing location`

The next section defines text that should be drawn on the scene. The first word defines how many text items need to be drawn. A value of $FFFF means there is no text in this scene. 

Examples:

`dc.w	$FFFF	; no text`

`dc.w	$0006	; there are 7 text items to draw`

If there are text items to draw, this word is followed by a list containing: address of string to display, base tile, and initial drawing location.

Example:

`dc.l	Day00IntroText	; location of string to display`

`dc.w	DIALOG_BASE_TILE+%0110000000000000	; base pattern`

`dc.l	VDP_VRAM_WRITE_A+$06800000	; initial drawing location`

Next is a list of objects in the scene. These are x,y points where something happens if the player interacts with them. The first word is the number of objects in the scene.

Example:

`dc.w	$0004	; there are 5 objects in the scene`

This is followed by the list of objects. The first word in each entry is the object ID followed by a word with the width+x-coordinate then height+y-coordinate. 
 
Example:

`dc.w	OBJ_WHATEVER`

`; 	%wwwwwwwxxxxxxxxx`

`dc.w	%0110000010000111`

`;	%hhhhhhhyyyyyyyyy`

`dc.w	%0101000100001000`

Next is the [collision data](https://github.com/huguesjohnson/RetailClerk89/tree/master/src/collision-maps) for the scene. The first word defines the size of the collision map. A value of $0000 means there is no collision data.

Examples:

`dc.w	DEFAULT_COLLISION_DATA_SIZE	; use default collision data size`

`dc.w	$0000	; no collision data`

This is followed by a long with the address of the collision data to load.

Example:

`dc.l	MapXXXCollision	; location of collision data`

The next section contains 4 words that define the exits for the scenes. These need to be [scene IDs](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/const_SceneIDs.X68) or $FFFF if there is no exit in that direction. The directions are ordered:

1. South

2. North

3. West

4. East

Example:

`dc.w	SCENE_ID_XX	; south exit goes to scene XX`

`dc.w	$FFFF	; no north exit`

`dc.w	SCENE_ID_XX	; west exit goes to scene YY`

`dc.w	$FFFF	; no east exit`

The next section defines NPC locations in the scene. When NPCs are loaded into the scene this is the place they will appear and how they will walk around. The first word sets the numbers of NPC slots for the scene.

Example:

`dc.w	$0000	; one npc slot`

This is followed by a list containing:

* Word defining starting x location of npc

* Word defining starting y location of npc

* Word defining starting direction of npc

* Word defining movement frequency of npc

* Long defining location of movement pattern for npc

* Word defining movement pattern length

Example:

`dc.w	$00CC	; starting x location of npc`

`dc.w	$00F0	; starting y location of npc`

`dc.w	DIRECTION_LEFT	; starting direction of npc`

`dc.w	$02FE	; movement frequency of npc`

`dc.l	NPCMovementScene0BStart	; location of movement pattern for npc`

`dc.w	(NPCMovementScene0BEnd-NPCMovementScene0BStart-1)	; pattern length`

In LoadScene [LoadScene](https://github.com/huguesjohnson/RetailClerk89/blob/master/src/sub_LoadScene.X68) there is a lookup to MEM_NPC_LOCATIONS to determine which NPCs should be loaded into these slots.

The last long value defines the address of the background music for the scene. A value of $00000000 means there is no background music for the scene.

Examples:

`dc.l	BGM_XXX	; location of background music`

`dc.l	0000000 ; no background music`