## Introduction
This page gives a brief run down on the format for the different types of custom files used in this project.


## Savefile
### Location
[src/Save/](https://github.com/djmorel/Pokemon-Demo/tree/master/src/Save)

### Description
The savefile tracks the player's saved progress in the game. Used to pull information to build the player (CharacterInfo file) and the last map the player was on (MapInfo file). Note that a player's screen and map coordinates listed in this file supersede the coordinates listed in a MapInfo file for the initial game load. If the player enters a new map, use the spawn coordinates listed in the MapInfo file instead.

### File Format
Line 1: Player name  
Line 2: Player gender (M or F)  
Line 3: CharacterInfo file path for the player's avatar  
Line 4: MapInfo file path for the last map the player was on  
Line 5: Player's screen coordinates on the last map  
Line 6: Player's map coordinates on the last map


## CharacterInfo
### Location
[src/InfoFiles/CharacterInfo/](https://github.com/djmorel/Pokemon-Demo/tree/master/src/InfoFiles/CharacterInfo)

### Description
Contains information about a given Character (player or NPC) including the Character's name, image asset, and Sprite frames.

### File Format
Line 1: Character name  
Line 2: Spritesheet file  
Line 3: Sprite information in format of "framesPerDirection" + ":" + "asset IDs for its Sprite frames (order of DOWN, LEFT, RIGHT, and UP)"


## MapInfo
### Location
[src/InfoFiles/MapInfo/](https://github.com/djmorel/Pokemon-Demo/tree/master/src/InfoFiles/MapInfo)

### Description
Contains information about how to build a particular WorldMap. Note that NPCs listed in the MapInfo file MUST be in order of top of the map to bottom so that CharacterManager::Render() presents the NPCs in the proper perspective (top NPCs rendered first, so are further "behind" the window's layers).

### File Format
Line 1: WorldMap file path
Line 2: Player start spawn point screen and map coordinates (where to initially place the player if going to the map's beginning)
Line 3: Player end spawn point screen and map coordinates (where to initially place the player if going to the map's end)
Lines 4 and onward: NPC information in format of "CharacterInfo file path" + ":" + "NPC default facing direction" : "NPC map coordinates"


## WorldMap
### Location
[src/Assets/WorldMaps/](https://github.com/djmorel/Pokemon-Demo/tree/master/src/Assets/WorldMaps)

### Description
Contains information on how to build the world elements within a map. Note that each row of the WorldMap MUST have the same number of columns as each other. Also note that spaces are ignored during WorldManager::readMap(), so they can be used by the designer for organization (it is recommended to remove spaces after designing so to reduce the number of read bytes and improve the read's performance).

### File Format
Each tile is separated by a comma, and the end of a row is appended with a semicolon. The tile information is in order of:  
"Tile's AssetID" + ":" + "Tile Type" + "Layered Item AssetID"  

For instance:  
8   ,10:1   ,10:1:37,-1:1   ;

Asset IDs for the Tile and Layered Item both refer to the indices of the AssetLookupTable. Tile Type refers to how the tile is treated. At the moment, there are 5 types of tiles, which are defined in [InfoFiles.h](https://github.com/djmorel/Pokemon-Demo/blob/master/src/InfoFiles/InfoFiles.h): DEFAULT, IMMOVABLE, ENCOUNTER, BATTLE, and LOADMAP. If a Tile Type isn't explicity stated, WorldManager::readMap() sets it to the DEFAULT type.


