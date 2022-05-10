### Diablo 2 & D2R
* Diablo 2 (2000)
Diablo 2 (aka "legacy" or short **D2L**) stores most of it's level data in binary encoded DS1 files
* D2R (2021)
Diablo 2 Ressurection still uses this information for it's classic-mode. 

D2R's new 3D-Engine (referred here as D2RHD) gets visual info about non-gameobjects (=most non-interactive elements) from .json files (found in it's **\data\hd**-folder)

### Editors
therefor for map editing you'll need to edit BOTH DS1 AND JSON files!
#### WinDS1-Edit
for D2L(=.ds1-files) there's a very robust & feature-complete Map-Editor: WinDS1-Edit
* create simple walk/non-walk (think of it as tile-based "walkmesh") information
* edit D2L-objects (like interactable NPCs and dynamic elements like lamps, fire, mists)
#### Unity-Preset-Editor
for DR2HD mode(=.json-files) you'll need the Unity-Editor (without it your map area would be a black void)
* the Unity Editor itself is pretty stable and various professional game companies use it
* BUT: Unity-Preset-Editor (=the plugin/script used to load & save .jsons) is still in early development and hasn't been tested.
* * see https://d2mods.info/forum/viewtopic.php?f=217&t=67238  &  https://github.com/pairofdocs/Unity-D2R-Scene-Editor for more info


### Units, scale, axis
* XYZ-axis note: **Y-axis ** is used as 3D dimension (height, up&down)
* units scale (no 3D):
* * Tiles: 1 tile in WinDS1-Edit = 10 units in UnityEditor
* * Objects: 1 "objecttile" WinDS1-Edit (in object mode) = 2 units in UnityEditor
### 3D-elements
* 3D-elements (like stairs) will distort imported DS1-reference elements (nojump/nowalk cubes, game-objects indicators)
* you'll need to adjust imported DS1-reference elements for every 3D-height you want to work on

### D2R-Prefabs
* D2R-Prefabs ("PrefabPlacementDefinitionComponent") as extra JSON files:
* * some maps have D2R-exclusive (=not found in classic D2) prefab elements
* * these are stored in separated json-files (usually starting with "pf_")
* * examples:
* * * data/hd/env/model/global/prop/act1/town/prefab/pf_town_blacksmith01.json
* * * data/hd/env/model/global/prop/act1/town/prefab/pf_town_tent03.json