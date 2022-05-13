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

Somehow combines with arg0 to specify destination within a scene

### Arg 3

This is mostly set to 0, with two exceptions:
* The Inside Hyrule Castle portal uses a value of 10, which causes that portal to use the longer animation for the first time you enter Lorule.
* The portal south of Eastern Ruins uses a value of 1, but the reason is unclear.

### Args 4 + 5

Unknown, appears set to 4 for all portals that aren't inside Hyrule Castle or Lorule Castle

### Args 6 + 7

These two arguments are for the flags controlling the portal icons on the bottom screen. The convention used seems to be to place the entrance portal flag in argument 6 and the destination portal flag in argument 7, and then both are activated once the screen transition is activated.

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

### Arg 12

Unknown, always 0

### Arg 13

Unknown, always 0.0 (float value)

# Loading Zone Data

#### How this information is organized

The arguments provided with each location are those that will bring the player _to_ the Destination Scene at the portal with the Destination UNQ. If you look in the game files you may be confused as portal AreaChangeScene objects do not contain their own coordinates, but those of their destination. I've chosen to organize them this way for usability purposes.

## Portals

### Hyrule

| Destination | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | Scene | UNQ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Outside Link's House | 20 | 5 | 2 | 0 | 4 | 4 | 832 | 802 | 0 | 0 | 0 | 26 | 0 | 0.0 | FieldLight 27 | 68 |
| Southern Ruins Pillar | 20 | 5 | 8 | 0 | 4 | 4 | 856 | 826 | 0 | 0 | 0 | 32 | 0 | 0.0 | FieldLight 33 | 298 |
| To Misery Mire | 3 | 5 | 2 | 0 | 4 | 4 | 841 | 811 | 0 | 0 | 0 | 36 | 0 | 0.0 | FieldLight 37 | 29 |
| Haunted Grove Upper Portal | 20 | 5 | 8 | 0 | 4 | 4 | 834 | 804 | 0 | 0 | 0 | 31 | 0 | 0.0 | FieldLight 32 | 56 |
| Haunted Grove Lower Portal | 21 | 5 | 8 | 0 | 4 | 4 | 833 | 803 | 0 | 0 | 0 | 31 | 0 | 0.0 | FieldLight 32 | 60 |
| Lake Hylia South West Portal | 20 | 5 | 2 | 0 | 4 | 4 | 851 | 821 | 0 | 0 | 0 | 34 | 0 | 0.0 | FieldLight 35 | 76 |
| Portal by Bird Guy Bridge | 5 | 5 | 2 | 0 | 4 | 4 | 850 | 820 | 0 | 0 | 0 | 28 | 0 | 0.0 | FieldLight 29 | 46 |
| Back of Sahasrahla's House | 13 | 5 | 8 | 0 | 4 | 4 | 839 | 809 | 0 | 0 | 0 | 15 | 0 | 0.0 | FieldLight 16 | 275 |
| Stylish Woman's House | 1 | 5 | 6 | 0 | 4 | 4 | 831 | 801 | 0 | 0 | 2 | 13 | 0 | 0.0 | IndoorLight 14 | 7 |
| Inside Sanctuary | 3 | 5 | 10 | 0 | 4 | 4 | 853 | 823 | 0 | 0 | 2 | 10 | 0 | 0.0 | IndoorLight 11 | 21 |
| Sanctuary Cave | 20 | 5 | 2 | 0 | 4 | 4 | 854 | 824 | 0 | 0 | 0 | 11 | 0 | 0.0 | FieldLight 12 | 107 |
| Lost Woods Pillar | 25 | 5 | 6 | 0 | 4 | 4 | 838 | 808 | 0 | 0 | 0 | 0 | 0 | 0.0 | FieldLight 1 | 227 |
| Inside Rosso's House | 1 | 5 | 6 | 0 | 4 | 4 | 840 | 810 | 0 | 0 | 2 | 9 | 0 | 0.0 | IndoorLight 10 | 19 |
| Behind Waterfall | 4 | 5 | 2 | 0 | 4 | 4 | 835 | 805 | 0 | 0 | 0 | 12 | 0 | 0.0 | FieldLight 13 | 30 |
| Near Hyrule Hotfoot | 2 | 5 | 2 | 0 | 4 | 4 | 852 | 822 | 0 | 0 | 0 | 35 | 0 | 0.0 | FieldLight 36 | 30 |
| Eastern Ruins South Portal | 20 | 5 | 2 | 0 | 4 | 4 | 837 | 807 | 0 | 0 | 0 | 29 | 0 | 0.0 | FieldLight 30 | 54 |
| Eastern Ruins Pillar Portal | 4 | 5 | 8 | 0 | 4 | 4 | 836 | 806 | 0 | 0 | 0 | 21 | 0 | 0.0 | FieldLight 22 | 33 |
| South of Zora's Domain | 20 | 5 | 4 | 0 | 4 | 4 | 857 | 827 | 0 | 0 | 0 | 14 | 0 | 0.0 | FieldLight 15 | 41 |
| Death Mountain 1st Portal | 20 | 5 | 2 | 0 | 4 | 4 | 848 | 818 | 0 | 0 | 0 | 2 | 0 | 0.0 | FieldLight 3 | 361 |
| Rosso's Ore Mine | 8 | 5 | 6 | 0 | 4 | 4 | 855 | 825 | 0 | 0 | 0 | 3 | 0 | 0.0 | FieldLight 4 | 111 |
| Death Mountain Island Portal | 7 | 5 | 2 | 0 | 4 | 4 | 849 | 819 | 0 | 0 | 0 | 3 | 0 | 0.0 | FieldLight 4 | 65 |
| Desert ??? Portal | 7 | 5 | 2 | 0 | 4 | 4 | 846 | 816 | 0 | 0 | 0 | 30 | 0 | 0.0 | FieldLight 31 | 16 |
| Desert ??? Portal | 10 | 5 | 2 | 0 | 4 | 4 | 847 | 817 | 0 | 0 | 0 | 30 | 0 | 0.0 | FieldLight 31 | 40 |
| Desert ??? Portal | 11 | 5 | 10 | 0 | 4 | 4 | 843 | 813 | 0 | 0 | 0 | 30 | 0 | 0.0 | FieldLight 31 | 41 |
| Desert ??? Portal | 12 | 5 | 10 | 0 | 4 | 4 | 842 | 812 | 0 | 0 | 0 | 30 | 0 | 0.0 | FieldLight 31 | 42 |
| Desert ??? Portal | 13 | 5 | 2 | 0 | 4 | 4 | 844 | 814 | 0 | 0 | 0 | 30 | 0 | 0.0 | FieldLight 31 | 43 |
| Desert ??? Portal | 15 | 5 | 2 | 0 | 4 | 4 | 845 | 815 | 0 | 0 | 0 | 30 | 0 | 0.0 | FieldLight 31 | 45 |
| Inside Hyrule Castle | 3 | 5 | 10 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 6 | 0 | 0.0 | IndoorLight 7 | 10 |

### Lorule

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

## Entrances & Exits

### IndoorLight1
| Destination | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | Scene | UNQ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ravio's Shop Exit | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | IndoorLight1 | 24 |

### FieldLight27

| Destination | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | Scene | UNQ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Ravio's Shop Entrance | 5 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 26 | 0 | FieldLight27 | 51 |

more to come...