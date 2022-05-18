| ID | 0x08 | 8 |
| --- | --- | --- |

This object changes the game scene when Link comes in contact with it. Multiple types of scene transition are controlled by this object, including bridging adjacent areas on the overworld, load new areas e.g. by entering a cave/house, or entering portals while merged to transition between Hyrule and Lorule.

# Arguments

### Arg 0

Corresponds to the spawn point (`ID`: 7)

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


### Arg 2

Unclear, seems to usually be 1 except for Portals.

### Arg 3

This is mostly set to 0, with two exceptions:
* The Inside Hyrule Castle portal uses a value of 10, which causes that portal to use the longer animation for the first time you enter Lorule.
* The portal south of Eastern Ruins uses a value of 1, but the reason is unclear.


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

(update incoming...)

| Destination | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | Scene | UNQ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outside Vacant House | 20 | 5 | 1 | 0 | 4 | 4 | 802 | 832 | 0 | 0 | 1 | 26 | 0 | 0.0 | FieldDark 27 | 57 |
| Southern Ruins Pillar | 20 | 5 | 7 | 0 | 4 | 4 | 826 | 856 | 0 | 0 | 1 | 32 | 0 | 0.0 | FieldDark 33 | 216 |
| Misery Mire Entrance | 3 | 5 | 1 | 0 | 4 | 4 | 811 | 841 | 0 | 0 | 1 | 36 | 0 | 0.0 | FieldDark 37 | 32 |
| Haunted Grove Lower Portal | 20 | 5 | 11 | 0 | 4 | 4 | 804 | 834 | 0 | 0 | 1 | 31 | 0 | 0.0 | FieldDark 32 | 86 |
| Haunted Grove Upper Portal | 21 | 5 | 11 | 0 | 4 | 4 | 803 | 833 | 0 | 0 | 1 | 31 | 0 | 0.0 | FieldDark 32 | 93 |
| Lake Lolia South West Portal | 20 | 5 | 1 | 0 | 4 | 4 | 821 | 851 | 0 | 0 | 1 | 34 | 0 | 0.0 | FieldDark 35 | 30 |
| Turtle Rock North River | 5 | 5 | 1 | 0 | 4 | 4 | 820 | 850 | 0 | 0 | 1 | 28 | 0 | 0.0 | FieldDark 29 | 53 |
| Skull Woods Back of House | 13 | 5 | 7 | 0 | 4 | 4 | 809 | 839 | 0 | 0 | 1 | 15 | 0 | 0.0 | FieldDark 16 | 92 |
| Thieves' Town | 10 | 5 | 5 | 0 | 4 | 4 | 801 | 831 | 0 | 0 | 1 | 15 | 0 | 0.0 | FieldDark 16 | 56 |
| Inside Graveyard Sanctuary | 3 | 5 | 9 | 0 | 4 | 4 | 823 | 853 | 0 | 0 | 5 | 4 | 0 | 0.0 | CaveDark 5 | 8 |
| Lorule Graveyard Ledge | 20 | 5 | 1 | 0 | 4 | 4 | 824 | 854 | 0 | 0 | 1 | 11 | 0 | 0.0 | FieldDark 12 | 20 |
| Skull Woods Pillar | 25 | 5 | 5 | 0 | 4 | 4 | 808 | 838 | 0 | 0 | 1 | 0 | 0 | 0.0 | FieldDark 1 | 366 |
| Skull Woods Cucco Shack | 3 | 5 | 5 | 0 | 4 | 4 | 810 | 840 | 0 | 0 | 1 | 1 | 0 | 0.0 | FieldDark 2 | 135 |
| Behind Waterfall | 4 | 5 | 1 | 0 | 4 | 4 | 805 | 835 | 0 | 0 | 1 | 12 | 0 | 0.0 | FieldDark 13 | 60 |
| Near Hyrule Hotfoot | 2 | 5 | 1 | 0 | 4 | 4 | 822 | 852 | 0 | 0 | 1 | 35 | 0 | 0.0 | FieldDark 36 | 43 |
| Dark Ruins South | 20 | 5 | 1 | 1 | 4 | 4 | 807 | 837 | 0 | 0 | 1 | 29 | 0 | 0.0 | FieldDark 30 | 27 |
| Dark Ruins Pillar | 4 | 5 | 7 | 0 | 4 | 4 | 806 | 836 | 0 | 0 | 1 | 21 | 0 | 0.0 | FieldDark 22 | 26 |
| South of Ku's Domain | 0 | 5 | 3 | 0 | 4 | 4 | 827 | 857 | 0 | 0 | 1 | 14 | 0 | 0.0 | FieldDark 15 | 110 |
| Death Mountain 1st Portal | 3 | 5 | 1 | 0 | 4 | 4 | 818 | 848 | 0 | 0 | 1 | 2 | 0 | 0.0 | FieldDark 3 | 45 |
| Rosso's Ore Mine | 7 | 5 | 5 | 0 | 4 | 4 | 825 | 855 | 0 | 0 | 1 | 3 | 0 | 0.0 | FieldDark 4 | 70 |
| Death Mountain Island Portal | 3 | 5 | 1 | 0 | 4 | 4 | 819 | 849 | 0 | 0 | 1 | 3 | 0 | 0.0 | FieldDark 4 | 29 |
| Misery Mire ?? Portal | 2 | 5 | 1 | 0 | 4 | 4 | 816 | 846 | 0 | 0 | 1 | 30 | 0 | 0.0 | FieldDark 31 | 13 |
| Misery Mire ?? Portal | 10 | 5 | 1 | 0 | 4 | 4 | 817 | 847 | 0 | 0 | 1 | 30 | 0 | 0.0 | FieldDark 31 | 53 |
| Misery Mire ?? Portal | 11 | 5 | 9 | 0 | 4 | 4 | 813 | 843 | 0 | 0 | 1 | 30 | 0 | 0.0 | FieldDark 31 | 54 |
| Misery Mire ?? Portal | 12 | 5 | 9 | 0 | 4 | 4 | 812 | 842 | 0 | 0 | 1 | 30 | 0 | 0.0 | FieldDark 31 | 55 |
| Misery Mire ?? Portal | 13 | 5 | 1 | 0 | 4 | 4 | 814 | 844 | 0 | 0 | 1 | 30 | 0 | 0.0 | FieldDark 31 | 56 |
| Misery Mire ?? Portal | 15 | 5 | 1 | 0 | 4 | 4 | 815 | 845 | 0 | 0 | 1 | 30 | 0 | 0.0 | FieldDark 31 | 58 |
| Inside Lorule Castle | 1 | 5 | 9 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 4 | 0 | 0.0 | IndoorDark 5 | 14 |
