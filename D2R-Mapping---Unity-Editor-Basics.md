### Units, scale, axis
* XYZ-axis note: **Y-axis ** is used as 3D dimension (height, up&down)
* units scale (no 3D):
** Tiles: 1 tile in WinDS1-Edit = 10 units in unity

### 3D-elements
* 3D-elements (like stairs) will distort imported DS1-reference elements (nojump/nowalk cubes, game-objects indicators)
* you'll need to adjust imported DS1-reference elements for every 3D-height you want to work on

### D2R-Prefabs
* D2R-Prefabs ("PrefabPlacementDefinitionComponent") as extra JSON files:
** some maps have D2R-exclusive (=not found in classic D2) prefab elements
** these are stored in separated json-files (usually starting with "pf_")
** examples:
*** data/hd/env/model/global/prop/act1/town/prefab/pf_town_blacksmith01.json
*** data/hd/env/model/global/prop/act1/town/prefab/pf_town_tent03.json