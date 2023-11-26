| ID (Dec) | ID (Hex) | Name | Description |
| --- | --- | --- | --- |
| 8 | 0x08 | AreaChangeScene | Standard Loading Zone |
| 19 | 0x13 | AreaWarpHole | Dungeon Midway |
| 208 | 0xD0 | AreaWarpTile | Warp Tile |
| 469 | 0x1D5 | MojWarpSages | Chamber of Sages Warp |



Loading Zone objects change the game scene when Link touches them. Multiple types of scene transitions are controlled by these objects, including bridging adjacent areas on the overworld, load new areas e.g. by entering a cave/house, or entering portals while merged to transition between Hyrule and Lorule. They all use the 0, 10, and 11 arguments to determine their destination coordinates.

# Arguments

### Arg 0 - Spawn Point

Corresponds to the Spawn Point (`ID`: 7) of the destination Course and Stage.

### Arg 1 - Loading Zone Type

| Value | Type | Notes |
| --- | --- | --- |
| 0 | Normal | This is the usual type of loading zone, such as entering houses or caves, etc. |
| 1 | Hole | |
| 2 | Up Stairs | Stairs going up, plays a sound and the camera pans to show Link going up |
| 3 | Down Stairs | Stairs going down, plays a sound and the camera pans to show Link going down |
| 4 | Ceiling | Mostly found in House of Gales, accessed via Wind blowing Link upward into them |
| 5 | Portal | Link must be Merged into a wall to activate these |
| 6 | Dungeon Exit | |
| 7 | Treacherous Tower | Loading Zones leading to the next floor |
| 8 | Fake Up Stairs | Plays a stair climbing sound but Link does not actually climb any stairs |
| 9 | Fake Down Stairs | Plays a stair climbing sound but Link does not actually descend any stairs |


### Arg 2 - Type

This is always set to 1, except for Portals.

For Portals, it determines the visual appearance, size, shape, and angle of the Portal and its underlying loading zone.
- Odd numbered Portals (1, 3, 5, 7, 9, and 11) can be found in Lorule, have a white light effect, and (are intended to) lead to Hyrule.
- Even numbered Portals (2, 4, 6, 8, and 10) can be found in Hyrule, have a dark fog gushing out the bottom, and (are intended to) lead to Lorule.

### Arg 3

Unclear, this is mostly set to 0 with a few exceptions.


### Args 6 + 7

These two arguments are for the flags controlling the portal icons on the bottom screen. The convention used seems to be to place the destination portal flag in argument 6 and the entrance portal flag in argument 7, and then both are activated once the screen transition is activated.

### Args 10 + 11 - Destination Scene

These two arguments combine to specify the destination scene. Argument 10 controls the type of scene, and Argument 11 is the scene index.

(arg10) + (arg11 + 1) --> Destination Scene 

Examples:
* arg10=0, arg11=0 --> FieldLight 1
* arg10=1, arg11=34 --> FieldDark 35
* arg10=3, arg11=4 --> IndoorDark 5

| Arg 10 | Scene Type |
| ------------ | ---------- |
| 0 | FieldLight |
| 1 | FieldDark |
| 2 | IndoorLight|
| 3 | IndoorDark |
| 4 | CaveLight |
| 5 | CaveDark |
| 6 |  |
| 7 | CrossBattle |
| 8 | Demo |
| 9 | DungeonEast |
| 10 | DungeonWind |
| 11 | DungeonHera |
| 12 | DungeonCastle |
| 13 | DungeonDark |
| 14 | DungeonWater |
| 15 | DungeonDokuro |
| 16 | DungeonHagure |
| 17 | DungeonIce |
| 18 | DungeonSand |
| 19 | DungeonKame |
| 20 | DungeonGanon |
| 21 | DungeonBoss |
| 22 | AttractionLight |
| 23 | AttractionDark |
| 24 | EnemyAttackS |
| 25 | EnemyAttackM |
| 26 | EnemyAttackL |

# Loading Zone Data

**How this information is organized:**

- The Scene and UNQ columns combine to identify a specific loading zone in the game.

- Every loading zone in the game, except hole entrances, has a matching spawn point at roughly the same location. The 0/10/11 arguments provided are the coordinates that will bring the player to each loading zone's matching spawn point. Note that this is not how the coordinates are found in the game files, where instead coordinates for a destination will be found in a different scene.

- Portals have an additional flag to activate their matching icon on the bottom screen.

## Hyrule

| Destination | Type | Scene | UNQ | 0 | 10 | 11 | Portal Flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Amida Cave Lower | Entrance_H | FieldLight3 | 94 | 8 | 0 | 2 | - |
| Amida Cave Lower | Exit_H | CaveLight2 | 50 | 0 | 4 | 1 | - |
| Amida Cave Middle Left | Entrance_H | FieldLight3 | 190 | 21 | 0 | 2 | - |
| Amida Cave Middle Left | Exit_H | CaveLight2 | 66 | 21 | 4 | 1 | - |
| Amida Cave Middle Right | Entrance_H | FieldLight3 | 193 | 22 | 0 | 2 | - |
| Amida Cave Middle Right | Exit_H | CaveLight2 | 99 | 22 | 4 | 1 | - |
| Amida Cave Top | Entrance_H | FieldLight3 | 195 | 23 | 0 | 2 | - |
| Amida Cave Top | Exit_H | CaveLight2 | 70 | 23 | 4 | 1 | - |
| Bee Guy's House | Entrance_H | FieldLight16 | 208 | 11 | 0 | 15 | - |
| Bee Guy's House | Exit_H | IndoorLight17 | 5 | 0 | 2 | 16 | - |
| Blacksmith | Entrance_H | FieldLight21 | 79 | 4 | 0 | 21 | - |
| Blacksmith | Exit_H | IndoorLight19 | 2 | 0 | 2 | 18 | - |
| Blacksmith Cave | Entrance_H | FieldLight21 | 150 | 6 | 0 | 20 | - |
| Blacksmith Cave | Exit_H | CaveLight16 | 4 | 0 | 4 | 15 | - |
| Cucco Dungeon | Entrance_H | FieldLight32 | 62 | 3 | 0 | 31 | - |
| Cucco Dungeon | Exit_H | AttractionLight3 | 12 | 0 | 22 | 2 | - |
| Cucco House Front | Entrance_H | FieldLight16 | 403 | 18 | 0 | 15 | - |
| Cucco House Front | Exit_H | IndoorLight9 | 4 | 0 | 2 | 8 | - |
| Cucco House Rear | Rear_Entrance_H | FieldLight16 | 404 | 19 | 0 | 15 | - |
| Cucco House Rear | Rear_Exit_H | IndoorLight9 | 5 | 1 | 2 | 8 | - |
| Death Mountain West | Portal_H | FieldLight3 | 361 | 20 | 0 | 2 | 818 |
| Desert Fairy Cave | Entrance_H | FieldLight31 | 63 | 17 | 0 | 30 | - |
| Desert Fairy Cave | Exit_H | CaveLight8 | 5 | 0 | 4 | 7 | - |
| Desert Left Pillar Portal | Portal_H | FieldLight31 | 41 | 11 | 0 | 30 | 813 |
| Desert Middle Portal | Portal_H | FieldLight31 | 43 | 13 | 0 | 30 | 814 |
| Desert North Portal | Portal_H | FieldLight31 | 40 | 10 | 0 | 30 | 817 |
| Desert Palace 1F | Entrance_H | FieldLight31 | 10 | 2 | 0 | 30 | - |
| Desert Palace 1F | Exit_H | DungeonSand1 | 38 | 0 | 18 | 0 | - |
| Desert Palace 1F Side | Entrance_H | FieldLight31 | 12 | 4 | 0 | 30 | - |
| Desert Palace 1F Side | Exit_H | DungeonSand1 | 36 | 16 | 18 | 0 | - |
| Desert Palace 2F | Entrance_H | FieldLight31 | 19 | 5 | 0 | 30 | - |
| Desert Palace 2F | Exit_H | DungeonSand2 | 11 | 0 | 18 | 1 | - |
| Desert Palace 3F | Entrance_H | FieldLight31 | 21 | 6 | 0 | 30 | - |
| Desert Palace 3F | Exit_H | DungeonSand3 | 20 | 9 | 18 | 2 | - |
| Desert Right Pillar Portal | Portal_H | FieldLight31 | 42 | 12 | 0 | 30 | 812 |
| Desert SW Portal | Portal_H | FieldLight31 | 45 | 15 | 0 | 30 | 815 |
| DM Big Fairy Cave | Entrance_H | FieldLight4 | 56 | 6 | 0 | 3 | - |
| DM Big Fairy Cave | Exit_H | CaveLight24 | 5 | 0 | 4 | 23 | - |
| DM Bomb Cave | Entrance_H | FieldLight3 | 184 | 12 | 0 | 2 | - |
| DM Bomb Cave | Exit_H | CaveLight3 | 51 | 2 | 4 | 2 | - |
| DM Fairy Cave | Entrance_H | FieldLight3 | 188 | 14 | 0 | 2 | - |
| DM Fairy Cave | Exit_H | CaveLight3 | 53 | 4 | 4 | 2 | - |
| DM Weather Vane Cave | Entrance_H | FieldLight3 | 183 | 13 | 0 | 2 | - |
| DM Weather Vane Cave | Exit_H | CaveLight3 | 50 | 3 | 4 | 2 | - |
| Donkey Cave Ledge | Entrance_H | FieldLight3 | 83 | 6 | 0 | 2 | - |
| Donkey Cave Ledge | Exit_H | CaveLight1 | 62 | 1 | 4 | 0 | - |
| Donkey Cave Lower | Entrance_H | FieldLight3 | 82 | 5 | 0 | 2 | - |
| Donkey Cave Lower | Exit_H | CaveLight1 | 64 | 0 | 4 | 0 | - |
| Donkey Cave Top | Entrance_H | FieldLight3 | 84 | 7 | 0 | 2 | - |
| Donkey Cave Top | Exit_H | CaveLight1 | 63 | 2 | 4 | 0 | - |
| Eastern Big Fairy Cave | Entrance_H | FieldLight29 | 49 | 4 | 0 | 29 | - |
| Eastern Big Fairy Cave | Exit_H | CaveLight12 | 5 | 0 | 4 | 11 | - |
| Eastern Bomb Cave Bottom | Entrance_H | FieldLight20 | 161 | 7 | 0 | 19 | - |
| Eastern Bomb Cave Bottom | Exit_H | CaveLight29 | 3 | 0 | 4 | 28 | - |
| Eastern Bomb Cave Top | Entrance_H | FieldLight20 | 160 | 6 | 0 | 19 | - |
| Eastern Bomb Cave Top | Exit_H | CaveLight29 | 4 | 1 | 4 | 28 | - |
| Eastern Cave | Entrance_H | FieldLight20 | 162 | 8 | 0 | 19 | - |
| Eastern Cave | Exit_H | CaveLight30 | 3 | 0 | 4 | 29 | - |
| Eastern Cave | Rear_Entrance_H | FieldLight14 | 75 | 4 | 0 | 13 | - |
| Eastern Cave | Rear_Exit_H | CaveLight30 | 4 | 1 | 4 | 29 | - |
| Eastern Fairy Cave | Entrance_H | FieldLight30 | 71 | 0 | 0 | 29 | - |
| Eastern Fairy Cave | Exit_H | CaveLight10 | 5 | 0 | 4 | 9 | - |
| Eastern Palace | Entrance_H | FieldLight20 | 36 | 0 | 0 | 19 | - |
| Eastern Palace | Exit_H | DungeonEast1 | 31 | 0 | 9 | 0 | - |
| Eastern Ruins Pillar Portal | Portal_H | FieldLight22 | 33 | 4 | 0 | 21 | 806 |
| Eastern Ruins SE Portal | Portal_H | FieldLight30 | 54 | 20 | 0 | 29 | 807 |
| Fire Cave Bottom | Entrance_H | FieldLight4 | 54 | 5 | 0 | 3 | - |
| Fire Cave Bottom | Exit_H | CaveLight25 | 108 | 6 | 4 | 24 | - |
| Fire Cave Middle Left | Entrance_H | FieldLight4 | 52 | 3 | 0 | 3 | - |
| Fire Cave Middle Left | Exit_H | CaveLight25 | 106 | 4 | 4 | 24 | - |
| Fire Cave Middle Right | Entrance_H | FieldLight4 | 53 | 4 | 0 | 3 | - |
| Fire Cave Middle Right | Exit_H | CaveLight25 | 107 | 5 | 4 | 24 | - |
| Fire Cave Top | Entrance_H | FieldLight4 | 51 | 2 | 0 | 3 | - |
| Fire Cave Top | Exit_H | CaveLight25 | 105 | 0 | 4 | 24 | - |
| Flippers Dungeon | Entrance_H | FieldLight33 | 330 | 0 | 0 | 32 | - |
| Flippers Dungeon | Exit_H | AttractionLight2 | 9 | 0 | 22 | 1 | - |
| Floating Island Portal | Portal_H | FieldLight4 | 65 | 7 | 0 | 3 | 819 |
| Fortune-Teller | Entrance_H | FieldLight9 | 68 | 4 | 0 | 8 | - |
| Fortune-Teller | Exit_H | IndoorLight18 | 5 | 0 | 2 | 17 | - |
| Fortune-Teller Fairy Cave | Entrance_H | FieldLight9 | 92 | 5 | 0 | 8 | - |
| Fortune-Teller Fairy Cave | Exit_H | CaveLight21 | 3 | 0 | 4 | 20 | - |
| Fortune's Choice | Entrance_H | FieldLight16 | 283 | 14 | 0 | 15 | - |
| Fortune's Choice | Exit_H | IndoorLight20 | 5 | 0 | 2 | 19 | - |
| Graveyard Ledge Portal | Portal_H | FieldLight12 | 107 | 20 | 0 | 11 | 824 |
| Hookshot Dungeon | Entrance_H | FieldLight5 | 48 | 0 | 0 | 4 | - |
| Hookshot Dungeon | Exit_H | AttractionLight4 | 3 | 0 | 22 | 3 | - |
| House of Gales | Entrance_H | FieldLight35 | 43 | 0 | 0 | 34 | - |
| House of Gales | Exit_H | DungeonWind1 | 305 | 0 | 10 | 0 | - |
| Hyrule Castle Front Door | Entrance_H | FieldLight18 | 160 | 10 | 0 | 17 | - |
| Hyrule Castle Front Door | Exit_H | IndoorLight12 | 17 | 0 | 2 | 11 | - |
| Hyrule Castle Lower Left | Entrance_H | FieldLight18 | 374 | 16 | 0 | 17 | - |
| Hyrule Castle Lower Left | Exit_H | IndoorLight12 | 50 | 16 | 2 | 11 | - |
| Hyrule Castle Lower Right | Entrance_H | FieldLight18 | 375 | 15 | 0 | 17 | - |
| Hyrule Castle Lower Right | Exit_H | IndoorLight12 | 51 | 15 | 2 | 11 | - |
| Hyrule Castle Upper Left | Entrance_H | FieldLight18 | 159 | 12 | 0 | 17 | - |
| Hyrule Castle Upper Left | Exit_H | IndoorLight12 | 19 | 7 | 2 | 11 | - |
| Hyrule Castle Upper Right | Entrance_H | FieldLight18 | 154 | 11 | 0 | 17 | - |
| Hyrule Castle Upper Right | Exit_H | IndoorLight12 | 18 | 5 | 2 | 11 | - |
| Hyrule Hotfoot Portal | Portal_H | FieldLight36 | 30 | 2 | 0 | 35 | 822 |
| Ice Rod Cave Left | Entrance_H | FieldLight36 | 34 | 16 | 0 | 35 | - |
| Ice Rod Cave Left | Exit_H | CaveLight9 | 10 | 1 | 4 | 8 | - |
| Ice Rod Cave Right | Entrance_H | FieldLight36 | 24 | 15 | 0 | 35 | - |
| Ice Rod Cave Right | Exit_H | CaveLight9 | 5 | 0 | 4 | 8 | - |
| Inside Hyrule Castle | Entrance_H | FieldLight18 | 155 | 0 | 0 | 17 | - |
| Inside Hyrule Castle | Exit_H | DungeonCastle1 | 15 | 0 | 12 | 0 | - |
| Kakariko Item Shop | Entrance_H | FieldLight16 | 269 | 9 | 0 | 15 | - |
| Kakariko Item Shop | Exit_H | IndoorLight8 | 5 | 0 | 2 | 7 | - |
| Kakariko Jail | Entrance_H | FieldLight16 | 396 | 17 | 0 | 15 | - |
| Kakariko Jail | Exit_H | IndoorLight3 | 4 | 0 | 2 | 2 | - |
| Kakariko Well | Entrance_H | FieldLight16 | 278 | 15 | 0 | 15 | - |
| Kakariko Well | Exit_H | CaveLight4 | 7 | 0 | 4 | 3 | - |
| Kakariko Well | Hole_Entrance_H | FieldLight16 | 277 | - | - | - | - |
| Kakariko Well | Hole_Exit_H | CaveLight4 | - | 1 | 4 | 3 | - |
| Lake Dark Cave | Entrance_H | FieldLight35 | 135 | 7 | 0 | 34 | - |
| Lake Dark Cave | Exit_H | CaveLight11 | 7 | 0 | 4 | 10 | - |
| Lake Hylia Portal | Portal_H | FieldLight35 | 76 | 20 | 0 | 34 | 821 |
| Lakeside Item Shop | Entrance_H | FieldLight35 | 86 | 6 | 0 | 34 | - |
| Lakeside Item Shop | Exit_H | IndoorLight6 | 5 | 0 | 2 | 5 | - |
| Lost Woods | Portal_H | FieldLight1 | 227 | 25 | 0 | 0 | 808 |
| Lower Paradox Portal | Portal_H | FieldLight32 | 60 | 21 | 0 | 31 | 803 |
| Maiamai Cave | Entrance_H | FieldLight35 | 140 | 8 | 0 | 34 | - |
| Maiamai Cave | Exit_H | CaveLight15 | 4 | 0 | 4 | 14 | - |
| Merge Dungeon | Entrance_H | FieldLight20 | 164 | 2 | 0 | 19 | - |
| Merge Dungeon | Exit_H | AttractionLight1 | 3 | 0 | 22 | 0 | - |
| Milk Bar | Entrance_H | FieldLight16 | 271 | 12 | 0 | 15 | - |
| Milk Bar | Exit_H | IndoorLight15 | 5 | 0 | 2 | 14 | - |
| Moldorm Cave Bottom | Entrance_H | FieldLight6 | 10 | 3 | 0 | 5 | - |
| Moldorm Cave Bottom | Exit_H | CaveLight19 | 4 | 0 | 4 | 18 | - |
| Moldorm Cave Ledge | Entrance_H | FieldLight6 | 138 | 4 | 0 | 5 | - |
| Moldorm Cave Ledge | Exit_H | CaveLight19 | 13 | 2 | 4 | 18 | - |
| Moldorm Cave Top | Entrance_H | FieldLight3 | 12 | 0 | 0 | 2 | - |
| Moldorm Cave Top | Exit_H | CaveLight19 | 5 | 1 | 4 | 18 | - |
| Outside Ravio's Shop | Portal_H | FieldLight27 | 68 | 20 | 0 | 26 | 802 |
| Portal behind Sahasrahla's House | Portal_H | FieldLight16 | 275 | 13 | 0 | 15 | 809 |
| Portal to Misery Mire | Portal_H | FieldLight37 | 29 | 3 | 0 | 36 | 811 |
| Ravio's Shop | Entrance_H | FieldLight27 | 51 | 5 | 0 | 26 | - |
| Ravio's Shop | Exit_H | IndoorLight1 | 24 | 1 | 2 | 0 | - |
| River Portal | Portal_H | FieldLight29 | 46 | 5 | 0 | 28 | 820 |
| Rosso Cave | Entrance_H | FieldLight2 | 95 | 3 | 0 | 1 | - |
| Rosso Cave | Exit_H | CaveLight6 | 7 | 0 | 4 | 5 | - |
| Rosso's House | Entrance_H | FieldLight2 | 88 | 0 | 0 | 1 | - |
| Rosso's House (duplicate?) | Entrance_H | FieldLight2 | 136 | 0 | 0 | 1 | - |
| Rosso's House | Exit_H | IndoorLight10 | 5 | 0 | 2 | 9 | - |
| Rosso's House | Portal_H | IndoorLight10 | 19 | 1 | 2 | 9 | 810 |
| Rosso's Ore Mine Portal | Portal_H | FieldLight4 | 111 | 8 | 0 | 3 | 825 |
| Rumor Guy Cave | Entrance_H | FieldLight1 | 233 | 5 | 0 | 0 | - |
| Rumor Guy Cave | Exit_H | CaveLight17 | 3 | 0 | 4 | 16 | - |
| Runaway Item-Seller Cave | Entrance_H | FieldLight33 | 314 | 7 | 0 | 32 | - |
| Runaway Item-Seller Cave | Exit_H | CaveLight27 | 3 | 0 | 4 | 26 | - |
| Sahasrahla's House Left | Entrance_H | FieldLight16 | 262 | 8 | 0 | 15 | - |
| Sahasrahla's House Left | Exit_H | IndoorLight16 | 11 | 1 | 2 | 15 | - |
| Sahasrahla's House Right | Entrance_H | FieldLight16 | 258 | 7 | 0 | 15 | - |
| Sahasrahla's House Right | Exit_H | IndoorLight16 | 4 | 0 | 2 | 15 | - |
| Sanctuary | Entrance_H | FieldLight11 | 103 | 0 | 0 | 10 | - |
| Sanctuary | Exit_H | IndoorLight11 | 7 | 1 | 2 | 10 | - |
| Sanctuary Gravestone | Entrance_H | FieldLight12 | 75 | 3 | 0 | 11 | - |
| Sanctuary Gravestone | Exit_H | CaveLight18 | 106 | 0 | 4 | 17 | - |
| Sanctuary Portal | Portal_H | IndoorLight11 | 21 | 3 | 2 | 10 | 823 |
| Sanctuary Portal Cave | Entrance_H | FieldLight12 | 125 | 4 | 0 | 11 | - |
| Sanctuary Portal Cave | Exit_H | CaveLight5 | 4 | 0 | 4 | 4 | - |
| Southern Ruins Big Fairy Cave | Entrance_H | FieldLight37 | 44 | 4 | 0 | 36 | - |
| Southern Ruins Big Fairy Cave | Exit_H | CaveLight20 | 5 | 0 | 4 | 19 | - |
| Southern Ruins Bomb Cave | Entrance_H | FieldLight33 | 319 | 8 | 0 | 32 | - |
| Southern Ruins Bomb Cave | Exit_H | CaveLight28 | 10 | 0 | 4 | 27 | - |
| Southern Ruins Fairy Cave | Entrance_H | FieldLight33 | 303 | 6 | 0 | 32 | - |
| Southern Ruins Fairy Cave | Exit_H | CaveLight26 | 5 | 0 | 4 | 25 | - |
| Southern Ruins Pillar Cave | Entrance_H | FieldLight33 | 316 | 9 | 0 | 32 | - |
| Southern Ruins Pillar Cave | Exit_H | CaveLight28 | 11 | 1 | 4 | 27 | - |
| Southern Ruins Pillar Portal | Portal_H | FieldLight33 | 298 | 20 | 0 | 32 | 826 |
| Spectacle Rock Left | Entrance_H | FieldLight3 | 305 | 26 | 0 | 2 | - |
| Spectacle Rock Left | Exit_H | CaveLight3 | 87 | 6 | 4 | 2 | - |
| Spectacle Rock Right | Entrance_H | FieldLight3 | 307 | 25 | 0 | 2 | - |
| Spectacle Rock Right | Exit_H | CaveLight3 | 85 | 5 | 4 | 2 | - |
| Stylish Woman Portal | Portal_H | IndoorLight14 | 7 | 1 | 2 | 13 | 801 | - |
| Stylish Woman's House | Entrance_H | FieldLight16 | 206 | 10 | 0 | 15 | - |
| Stylish Woman's House (duplicate?) | Entrance_H | FieldLight16 | 272 | 10 | 0 | 15 | - |
| Stylish Woman's House | Exit_H | IndoorLight14 | 5 | 0 | 2 | 13 | - |
| Tornado Rod Dungeon | Entrance_H | FieldLight13 | 37 | 0 | 0 | 12 | - |
| Tornado Rod Dungeon | Exit_H | AttractionLight5 | 3 | 0 | 22 | 4 | - |
| Tower of Hera | Entrance_H | FieldLight3 | 14 | 3 | 0 | 2 | - |
| Tower of Hera | Exit_H | DungeonHera1 | 758 | 0 | 11 | 0 | - |
| Upper Paradox Portal | Portal_H | FieldLight32 | 56 | 20 | 0 | 31 | 804 |
| Waterfall Portal | Portal_H | FieldLight13 | 30 | 4 | 0 | 12 | 805 |
| Witch's Hut | Entrance_H | FieldLight14 | 48 | 3 | 0 | 13 | - |
| Witch's Hut | Exit_H | IndoorLight2 | 8 | 0 | 2 | 1 | - |
| Woman's House | Entrance_H | FieldLight16 | 284 | 16 | 0 | 15 | - |
| Woman's House | Exit_H | IndoorLight21 | 5 | 0 | 2 | 20 | - |
| Zaganaga Portal | Portal_H | FieldLight31 | 16 | 7 | 0 | 30 | 816 |
| Zelda's Study Portal | Portal_H | IndoorLight7 | 10 | 3 | 2 | 6 | - |
| Zora's Domain | Entrance_H | FieldLight7 | 13 | 0 | 0 | 6 | - |
| Zora's Domain | Exit_H | CaveLight7 | 112 | 0 | 4 | 6 | - |
| Zora's Domain Portal | Portal_H | FieldLight15 | 41 | 20 | 0 | 14 | 827 | 

## Lorule

| Description | Type | Scene | UNQ | 0 | 10 | 11 | Portal Flag |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Big Bomb Flower Shop | Entrance_L | FieldDark24 | 45 | 0 | 1 | 23 | - |
| Big Bomb Flower Shop | Exit_L | IndoorDark3 | 32 | 1 | 3 | 2 | - |
| Boots Dungeon | Hole_Entrance_L | FieldDark26 | 43 | 4 | 1 | 25 | - |
| Boots Dungeon | Warp_Exit_L | AttractionDark1 | 25 | 0 | 23 | 0 | - |
| Church Cave | Entrance_L | FieldDark11 | 11 | 3 | 1 | 10 | - |
| Church Cave | Exit_L | CaveDark5 | 4 | 0 | 5 | 4 | - |
| Dark Cucco Shack Portal | Portal_L | FieldDark2 | 135 | 3 | 1 | 1 | 840 |
| Dark Maze Big Fairy Cave | Entrance_L | FieldDark30 | 38 | 2 | 1 | 29 | - |
| Dark Maze Big Fairy Cave | Exit_L | CaveDark13 | 5 | 0 | 5 | 12 | - |
| Dark Palace | Entrance_L | FieldDark20 | 36 | 5 | 1 | 19 | - |
| Dark Palace | Exit_L | DungeonDark2 | 151 | 0 | 13 | 1 | - |
| Dark Ruins Pillar Portal | Portal_L | FieldDark22 | 26 | 4 | 1 | 21 | 836 |
| Dark Sanctuary | Entrance_L | FieldDark12 | 130 | 10 | 1 | 11 | - |
| Dark Sanctuary | Exit_L | AttractionDark2 | 106 | 0 | 23 | 1 | - |
| Floating Island Portal | Portal_L | FieldDark4 | 29 | 3 | 1 | 3 | 849 |
| Floating Island Stairs | Rear_Entrance_L | FieldDark4 | 57 | 4 | 1 | 3 | - |
| Floating Island Stairs | Rear_Exit_L | CaveDark9 | 198 | 4 | 5 | 8 | - |
| Graveyard Cave Portal | Portal_L | CaveDark5 | 8 | 3 | 5 | 4 | 853 |
| Graveyard Ledge Portal | Portal_L | FieldDark12 | 20 | 20 | 1 | 11 | 854 |
| Haunted Grove Big Bomb Cave | Entrance_L | FieldDark32 | 91 | 3 | 1 | 31 | - |
| Haunted Grove Big Bomb Cave | Exit_L | CaveDark2 | 7 | 0 | 5 | 1 | - |
| Hilda's Study Portal | Portal_L | IndoorDark5 | 14 | 1 | 3 | 4 | - |
| Hinox Cave | Entrance_L | FieldDark15 | 73 | 3 | 1 | 14 | - |
| Hinox Cave | Exit_L | CaveDark6 | 3 | 0 | 5 | 5 | - |
| Ice Cave Bottom | Entrance_L | FieldDark4 | 59 | 6 | 1 | 3 | - |
| Ice Cave Bottom | Exit_L | CaveDark9 | 108 | 0 | 5 | 8 | - |
| Ice Cave Middle Left | Entrance_L | FieldDark4 | 60 | 0 | 1 | 3 | - |
| Ice Cave Middle Left | Exit_L | CaveDark9 | 106 | 2 | 5 | 8 | - |
| Ice Cave Middle Right | Entrance_L | FieldDark4 | 86 | 1 | 1 | 3 | - |
| Ice Cave Middle Right | Exit_L | CaveDark9 | 107 | 1 | 5 | 8 | - |
| Ice Cave Top | Entrance_L | FieldDark4 | 58 | 5 | 1 | 3 | - |
| Ice Cave Top | Exit_L | CaveDark9 | 105 | 5 | 5 | 8 | - |
| Ice Ruins | Entrance_L | FieldDark5 | 14 | 0 | 1 | 4 | - |
| Ice Ruins | Exit_L | DungeonIce1 | 21 | 0 | 17 | 0 | - |
| Ku's Domain Portal | Portal_L | FieldDark15 | 110 | 0 | 1 | 14 | 857 |
| Lake Lolia Item Shop | Entrance_L | FieldDark35 | 79 | 5 | 1 | 34 | - |
| Lake Lolia Item Shop | Exit_L | IndoorDark9 | 1 | 0 | 3 | 8 | - |
| Lake Lolia Portal | Portal_L | FieldDark35 | 30 | 20 | 1 | 34 | 851 |
| Lorule Blacksmith | Entrance_L | FieldDark21 | 8 | 2 | 1 | 20 | - |
| Lorule Blacksmith | Exit_L | IndoorDark4 | 4 | 0 | 3 | 3 | - |
| Lorule Castle | Entrance_L | FieldDark18 | 34 | 0 | 1 | 17 | - |
| Lorule Castle | Exit_L | DungeonGanon1 | 1528 | 0 | 20 | 0 | - |
| Lorule Coldfoot Fairy Cave | Entrance_L | FieldDark36 | 44 | 3 | 1 | 35 | - |
| Lorule Coldfoot Fairy Cave | Exit_L | CaveDark11 | 6 | 0 | 5 | 10 | - |
| Lorule Coldfoot Portal | Portal_L | FieldDark36 | 43 | 2 | 1 | 35 | 852 |
| Lorule Fortune-Teller | Entrance_L | FieldDark17 | 82 | 3 | 1 | 16 | - |
| Lorule Fortune-Teller | Exit_L | IndoorDark10 | 1 | 0 | 3 | 9 | - |
| Lorule Fortune's Choice | Entrance_L | FieldDark16 | 121 | 6 | 1 | 15 | - |
| Lorule Fortune's Choice | Exit_L | IndoorDark14 | 5 | 0 | 3 | 13 | - |
| Lorule Milk Bar | Entrance_L | FieldDark16 | 141 | 0 | 1 | 15 | - |
| Lorule Milk Bar | Exit_L | IndoorDark1 | 0 | 0 | 3 | 0 | - |
| Lower Paradox Portal | Portal_L | FieldDark32 | 86 | 20 | 1 | 31 | 834 |
| Mire Left Pillar Portal | Portal_L | FieldDark31 | 54 | 11 | 1 | 30 | 843 |
| Mire Middle Portal | Portal_L | FieldDark31 | 56 | 13 | 1 | 30 | 844 |
| Mire North Portal | Portal_L | FieldDark31 | 53 | 10 | 1 | 30 | 847 |
| Mire Right Pillar Portal | Portal_L | FieldDark31 | 55 | 12 | 1 | 30 | 842 |
| Mire SW Portal | Portal_L | FieldDark31 | 58 | 15 | 1 | 30 | 845 |
| Misery Mire Entrance Portal | Portal_L | FieldDark37 | 32 | 3 | 1 | 36 | 841 |
| River Portal | Portal_L | FieldDark29 | 53 | 5 | 1 | 28 | 850 |
| Rosso's Ore Mine Portal | Portal_L | FieldDark4 | 70 | 7 | 1 | 3 | 855 |
| Sand Rod Dungeon | Entrance_L | FieldDark37 | 57 | 4 | 1 | 36 | - |
| Sand Rod Dungeon | Exit_L | AttractionDark3 | 6 | 0 | 23 | 2 | - |
| SE Dark Maze Portal | Portal_L | FieldDark30 | 27 | 20 | 1 | 29 | 837 |
| Skull Woods Cave | Entrance_L | FieldDark1 | 507 | 26 | 1 | 0 | - |
| Skull Woods Cave | Exit_L | CaveDark8 | 6 | 0 | 5 | 7 | - |
| Skull Woods East Door | Entrance_L | FieldDark1 | 36 | 12 | 1 | 0 | - |
| Skull Woods East Door | Exit_L | DungeonDokuro1 | 274 | 22 | 15 | 0 | - |
| Skull Woods Front Door | Entrance_L | FieldDark1 | 31 | 10 | 1 | 0 | - |
| Skull Woods Front Door | Exit_L | DungeonDokuro1 | 55 | 0 | 15 | 0 | - |
| Skull Woods House Portal | Portal_L | FieldDark16 | 92 | 13 | 1 | 15 | 839 |
| Skull Woods Pillar Portal | Portal_L | FieldDark1 | 366 | 25 | 1 | 0 | 838 |
| Skull Woods Prize Door | Entrance_L | FieldDark1 | 275 | 20 | 1 | 0 | - |
| Skull Woods Prize Door | Exit_L | DungeonDokuro2 | 461 | 31 | 15 | 1 | - |
| Skull Woods South Door | Entrance_L | FieldDark1 | 35 | 11 | 1 | 0 | - |
| Skull Woods South Door | Exit_L | DungeonDokuro1 | 56 | 16 | 15 | 0 | - |
| Skull Woods West Door | Entrance_L | FieldDark1 | 34 | 13 | 1 | 0 | - |
| Skull Woods West Door | Exit_L | DungeonDokuro1 | 218 | 19 | 15 | 0 | - |
| Southern Ruins Pillar Portal | Portal_L | FieldDark33 | 216 | 20 | 1 | 32 | 856 |
| Swamp Cave | Entrance_L | FieldDark33 | 204 | 6 | 1 | 32 | - |
| Swamp Cave | Exit_L | CaveDark3 | 7 | 0 | 5 | 2 | - |
| Swamp Palace Foyer | Entrance_L | FieldDark33 | 158 | 0 | 1 | 32 | - |
| Swamp Palace Foyer | Exit_L | CaveDark1 | 11 | 1 | 5 | 0 | - |
| Thief Girl Cave | Entrance_L | FieldDark33 | 258 | 10 | 1 | 32 | - |
| Thief Girl Cave | Exit_L | CaveDark15 | 7 | 0 | 5 | 14 | - |
| Thief Girl's House | Entrance_L | FieldDark16 | 131 | 14 | 1 | 15 | - |
| Thief Girl's House | Exit_L | IndoorDark15 | 6 | 0 | 3 | 14 | - |
| Thieves' Hideout Left Door | Entrance_L | FieldDark16 | 54 | 5 | 1 | 15 | - |
| Thieves' Hideout Left Door | Exit_L | DungeonHagure1 | 35 | 0 | 16 | 0 | - |
| Thieves' Hideout Right Door | Entrance_L | FieldDark16 | 137 | 12 | 1 | 15 | - |
| Thieves' Hideout Right Door | Exit_L | DungeonHagure1 | 1287 | 38 | 16 | 0 | - |
| Thieves' Town Item Shop | Entrance_L | FieldDark16 | 111 | 9 | 1 | 15 | - |
| Thieves' Town Item Shop | Exit_L | IndoorDark13 | 12 | 0 | 3 | 12 | - |
| Thieves' Town Portal | Portal_L | FieldDark16 | 56 | 10 | 1 | 15 | 831 |
| Turtle Rock Center | Entrance_L | FieldDark35 | 29 | 6 | 1 | 34 | - |
| Turtle Rock Center | Exit_L | DungeonKame1 | 43 | 0 | 19 | 0 | - |
| Turtle Rock Left | Entrance_L | FieldDark35 | 121 | 8 | 1 | 34 | - |
| Turtle Rock Left | Exit_L | DungeonKame1 | 121 | 24 | 19 | 0 | - |
| Turtle Rock Right | Entrance_L | FieldDark35 | 122 | 7 | 1 | 34 | - |
| Turtle Rock Right | Exit_L | DungeonKame1 | 123 | 25 | 19 | 0 | - |
| Upper Paradox Portal | Portal_L | FieldDark32 | 93 | 21 | 1 | 31 | 833 |
| Vacant House Back | Rear_Entrance_L | FieldDark27 | 85 | 7 | 1 | 26 | - |
| Vacant House Back | Rear_Exit_L | IndoorDark11 | 33 | 1 | 3 | 10 | - |
| Vacant House Front | Entrance_L | FieldDark27 | 16 | 0 | 1 | 26 | - |
| Vacant House Front | Exit_L | IndoorDark11 | 27 | 0 | 3 | 10 | - |
| Vacant House Portal | Portal_L | FieldDark27 | 57 | 20 | 1 | 26 | 832 |
| Veteran Thief's House | Entrance_L | FieldDark16 | 130 | 7 | 1 | 15 | - |
| Veteran Thief's House | Exit_L | IndoorDark16 | 5 | 0 | 3 | 15 | - |
| Waterfall Portal | Portal_L | FieldDark13 | 60 | 4 | 1 | 12 | 835 |
| West DM Big Fairy Cave | Entrance_L | FieldDark3 | 118 | 0 | 1 | 2 | - |
| West DM Big Fairy Cave | Exit_L | CaveDark7 | 6 | 0 | 5 | 6 | - |
| West DM Portal | Portal_L | FieldDark3 | 45 | 3 | 1 | 2 | 848 |
| Zaganaga Portal | Portal_L | FieldDark31 | 13 | 2 | 1 | 30 | 846 |


## Cutscenes

| Destination | 0 | 10 | 11 |
| --- | --- | --- | --- |
| Intro Cutscene | 0 | 8 | 0 |
| Sanctuary Cutscene | 0 | 8 | 1 |
| Eastern Palace Cutscene | 0 | 8 | 2 |
| Yuga Revives Ganon Cutscene | 0 | 8 | 3 |
| Lorule Sacred Realm Story Cutscene | 0 | 8 | 4 |
| Begin Final Boss Cutscene | 0 | 8 | 5 |
| Yuganon Betrays Hilda Cutscene (shock) | 0 | 8 | 6 |
| After Final Boss Cutscene | 0 | 8 | 7 |
| Ending Cutscene | 0 | 8 | 8 |
| Title Screen Slideshow | 0 | 8 | 9 |

## Other

| Destination | 0 | 10 | 11 |
| --- | --- | --- | --- |
| Sacred Realm | 0 | 0 | 42 |