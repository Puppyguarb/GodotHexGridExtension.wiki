# Documentation

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`GodotHexGridExtension`](#class_godot_hex_grid_extension) | Contains the version string. That's pretty much it.
`class `[`HexGrid`](#class_hex_grid) | Manages and Manipulates Hexagonal Grids.
`class `[`HexTile`](#class_hex_tile) | Holds coordinate information for usage by the [HexGrid](#class_hex_grid).

# class `GodotHexGridExtension` 

```
class GodotHexGridExtension
  : public godot::Object
```  

Contains the version string. That's pretty much it.

# class `HexGrid` 

```
class HexGrid
  : public godot::Node3D
```  

Manages and Manipulates Hexagonal Grids.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual void `[`on_mouse_enter_tile`](#class_hex_grid_1a558e0b512a4647a5074e87c22adcb63d)`(int q,int r)` | When implemented inside the gdscript, and with connect signals enabled in spawn hex, will be called whenver the mouse enters a tile.
`public virtual void `[`on_mouse_exit_tile`](#class_hex_grid_1a0c73b40ffe3089b897554b009767cc50)`(int q,int r)` | When implemented inside the gdscript, and with connect signals enabled in spawn hex, will be called whenver the mouse exits a tile.
`public  `[`HexGrid`](#class_hex_grid_1acfd82bd2563b7548f6c9cecf75b57e84)`()` | 
`public std::string `[`convert_cube_to_string`](#class_hex_grid_1ab4b3d593ad5cf24282685ac749c7d629)`(std::tuple< int, int, int > cube_hex)` | Converts a given tuple into a string.
`public void `[`set_tile_size`](#class_hex_grid_1afc23b9fab3fc269c97306be6ed9551d8)`(float new_size)` | Sets the tile size.
`public float `[`get_tile_size`](#class_hex_grid_1a28466b06f8bf7452be82a34de0e4665c)`()` | Gets the tile size.
`public void `[`set_max_size`](#class_hex_grid_1af2b153ae1b339bf22e4745a18b54d68f)`(int new_size)` | Sets the max size of the grid.
`public int `[`get_max_size`](#class_hex_grid_1a2afe94c9e46dd9124f280d3db672e583)`()` | Gets the max size of the grid.
`public void `[`set_tile`](#class_hex_grid_1a5c520fcf97fd20c8a347296be7e05dda)`(const godot::Ref< godot::PackedScene > & new_scene)` | Sets the default tile.
`public godot::Ref< godot::PackedScene > `[`get_tile`](#class_hex_grid_1a1812e29347b1f606ecd5f33c224d3719)`()` | Gets the current default tile.
`public `[`HexTile`](#class_hex_tile)` * `[`spawn_hex`](#class_hex_grid_1a9a9ffcf78286b07bcda2655532a6d10e)`(int q,int r,bool connect_mouse_signals,const godot::Ref< godot::PackedScene > & tile_to_spawn)` | Spawns a tile at the designated coordinates, provided there is space in the grid and the coordinates are not occupied. NOTE: If you do enable connect mouse signals, you must implement on_mouse_enter_tile and on_mouse_exit_tile in your script.
`public `[`HexTile`](#class_hex_tile)` * `[`get_hex`](#class_hex_grid_1a7b5e15e39c5057a4059e46bd32432729)`(int q,int r)` | Gets the hex at the given coordinates, if it exists.
`public std::pair< int, int > `[`axial_add`](#class_hex_grid_1a3b71c960c77b32b675952ed236ced03c)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` | Adds two axial coordinates together, represented by pairs of integers.
`public std::pair< int, int > `[`axial_subtract`](#class_hex_grid_1adb2a5e40557bfe3145f501693a664e8d)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` | Subtracts the second hex from the first.
`public std::pair< int, int > `[`axial_scale`](#class_hex_grid_1a94a11f7c0274390daad65525a5e40c94)`(std::pair< int, int > hex,int factor)` | Multiplies an axial coordinate by a factor.
`public std::tuple< int, int, int > `[`cube_add`](#class_hex_grid_1a65fa71d53a9294b6925369535c0e5622)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` | Adds two cubic coordinates together.
`public std::tuple< int, int, int > `[`cube_subtract`](#class_hex_grid_1a7d9fdcac0cde998798539a4eaa4903ed)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` | Subtracts the second hex from the first.
`public std::tuple< int, int, int > `[`axial_to_cube`](#class_hex_grid_1a3e584b636c315ece235b0137b6daabb8)`(std::pair< int, int > axial_hex)` | Converts an axial coordinate into a cubic one.
`public std::pair< int, int > `[`cube_to_axial`](#class_hex_grid_1ac2f30a927e2ce4aa1f15cb85e731829e)`(std::tuple< int, int, int > cube_hex)` | Converts a cubic coordinate into an axial one.
`public std::tuple< int, int, int > `[`cube_rotate`](#class_hex_grid_1a452b2f35ebc97fceefdf0e4b8de2f290)`(std::tuple< int, int, int > hex_to_rotate,std::tuple< int, int, int > center,bool clockwise)` | Rotates a hex around a center 60'.
`public std::pair< int, int > `[`axial_rotate`](#class_hex_grid_1a0febd2c598afab355087c9ef6778e72f)`(std::pair< int, int > hex_to_rotate,std::pair< int, int > center,bool clockwise)` | Rotates a hex around a center 60'.
`public `[`HexTile`](#class_hex_tile)` * `[`rotate_hex`](#class_hex_grid_1acca5dfa1790d496008ad553dea800312)`(`[`HexTile`](#class_hex_tile)` * hex_to_rotate,`[`HexTile`](#class_hex_tile)` * center,int num_and_direction)` | Rotates a hex around a center in 60' increments.
`public godot::Array `[`rotate_hex_array`](#class_hex_grid_1a74b3682199765cd5eda5017b58bbe346)`(godot::Array hex_array,`[`HexTile`](#class_hex_tile)` * center,int num_and_direction)` | Rotates a hex array around a center in 60' increments. Intended for usage directly from Godot.
`public std::pair< int, int > `[`axial_round`](#class_hex_grid_1a1aa36c7c583a14fbfb22ff8def922cfe)`(std::pair< double, double > hex)` | Rounds an axial coordinate defined by a pair of doubles into a pair of ints. Intended for usage directly from Godot.
`public std::pair< int, int > `[`axial_mirror`](#class_hex_grid_1af2c430e8b7b024a08c67d01deb6a5f19)`(std::pair< int, int > hex,std::pair< int, int > origin,int mirror_type)` | Mirrors a hex along an origin.
`public std::tuple< int, int, int > `[`cube_mirror`](#class_hex_grid_1ab98a3a7a4489617c77d956c9984e51d4)`(std::tuple< int, int, int > hex,std::tuple< int, int, int > center,int mirror_type)` | Mirrors a hex along an origin.
`public `[`HexTile`](#class_hex_tile)` * `[`mirror_hex`](#class_hex_grid_1a7b6ba9c3ad37121dc76ee41a08639684)`(`[`HexTile`](#class_hex_tile)` * hex,`[`HexTile`](#class_hex_tile)` * origin,int mirror_type)` | Mirrors a hex along an origin. Intended for usage directly from Godot.
`public godot::Array `[`mirror_hex_array`](#class_hex_grid_1ae140b5781428652252019c716fc76f9d)`(godot::Array hex_array,`[`HexTile`](#class_hex_tile)` * origin,int mirror_type)` | Mirrors hexes along an origin. Intended for usage directly from Godot.
`public std::tuple< int, int, int > `[`cube_negate_hex`](#class_hex_grid_1a76794565771a20a07cc80d66285db760)`(std::tuple< int, int, int > hex,std::tuple< int, int, int > center)` | Negates a hex locally around a center.
`public `[`HexTile`](#class_hex_tile)` * `[`negate_hex_local`](#class_hex_grid_1ac6be9f3b4bf637352699d0b999321af6)`(`[`HexTile`](#class_hex_tile)` * hex,`[`HexTile`](#class_hex_tile)` * center)` | Negates a hex locally around a center.
`public std::tuple< int, int, int > `[`cube_round`](#class_hex_grid_1aecefa80ecd426f130ba2423381144f8b)`(std::tuple< double, double, double > cube_hex)` | Rounds a cubic coordinate from a tuple of doubles to a tuple of integers.
`public std::vector< std::pair< int, int > > `[`get_axial_line`](#class_hex_grid_1a481ce64e5e47d8494e24d5dcbf26f00d)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` | Gets a line from one hex to another in axial coordinates.
`public std::vector< std::tuple< int, int, int > > `[`get_cube_line`](#class_hex_grid_1ac8f34f8a4a43129c5c5bd055b11f4d4c)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` | Gets a line from one hex to another in cubic coordinates.
`public std::vector< std::tuple< int, int, int > > `[`get_cube_symmetric_line`](#class_hex_grid_1aa410de6b1c2c1b171778af536bbe33dd)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` | Gets a line from one hex to another in cubic coordinates. Mirrors around the y axis if the vector between the two hexes is negative.
`public godot::Array `[`get_line`](#class_hex_grid_1af9fe9340328da174db8c6f0f87c2dfc0)`(`[`HexTile`](#class_hex_tile)` * hex_one,`[`HexTile`](#class_hex_tile)` * hex_two,bool make_symmetric)` | Gets a line between two hexes, returning both end points and the hexes between them.
`public double `[`lerp`](#class_hex_grid_1a0e5003700a9771874d8af259b3430f44)`(double a,double b,double t)` | A simple lerp function. Advances a to the value of b by the percentage of t.
`public std::pair< double, double > `[`axial_lerp`](#class_hex_grid_1a4d9c55ab79bf360634ef7c9d733191a4)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two,double t)` | Lerps the first hex towards the second hex by the percentage of t.
`public float `[`calculate_distance_axial`](#class_hex_grid_1a2f38d85e6f226473a787377e7e33f66e)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` | Calculates the distance between two axial coordinates.
`public float `[`calculate_distance_hex`](#class_hex_grid_1a30122de4cd50b62ce04171cb49007785)`(`[`HexTile`](#class_hex_tile)` * tile1,`[`HexTile`](#class_hex_tile)` * tile2)` | Calculates the distance between two hexes. Intended for usage directly from Godot.
`public std::vector< std::pair< int, int > > `[`get_ring`](#class_hex_grid_1a6858c62414f1845488b157df86b87e30)`(int q,int r,int radius)` | Calculates a ring of axial hexes.
`public godot::Array `[`get_ring_hex`](#class_hex_grid_1abe8fe2c5b2478991ec387cf638e77b3c)`(`[`HexTile`](#class_hex_tile)` * center,int radius)` | Calculates a ring of hexes. Intended for usage directly from Godot.
`public std::vector< std::pair< int, int > > `[`get_spiral_ring`](#class_hex_grid_1aa7a553ab7962f2ff64ab021b8d3a6c99)`(int q,int r,int radius)` | Calculates several rings of hexes, in a sort of inward spiral. This can be an efficient way to get a count of hexes within a radius. Intended for usage directly from Godot.
`public godot::Array `[`get_spiral_ring_hex`](#class_hex_grid_1ad33a34417ab38c34c26c005d47159a61)`(`[`HexTile`](#class_hex_tile)` * center,int radius)` | Calculates a spiral ring of hexes by calculating multiple rings up to the radius.
`public std::unordered_map< long, `[`HexTile`](#class_hex_tile)` * > `[`breadth_first_search`](#class_hex_grid_1a9674ff9e0c05b7c0f514633524878dec)`(std::pair< int, int > origin,std::unordered_map< long, `[`HexTile`](#class_hex_tile)` * > visited)` | Searches outward in a breadth first search for every hex possible. Only stopped by those it has already visited.
`public godot::Array `[`breadth_first_search_hex`](#class_hex_grid_1a6abbec4ece38e91fcecf512544e60bb7)`(`[`HexTile`](#class_hex_tile)` * origin,godot::Array pre_visited)` | Searches outward in a breadth first search for every hex possible. Only stopped by those it has already visited. Intended for usage directly from Godot.
`public void `[`delete_hex`](#class_hex_grid_1a9162d6762d44bbde11a2832c641c6ee9)`(int q,int r)` | Deletes a hex at the given coordinates, if it exists. This calls queue free on the hex. Intended for usage directly from Godot.
`public `[`HexTile`](#class_hex_tile)` * `[`replace_hex`](#class_hex_grid_1a99c96f68fd78e705fb10f42b2e74ca6c)`(int q,int r,bool connect_mouse_signals,const godot::Ref< godot::PackedScene > & tile_to_replace_with)` | Deletes the hex at the coordinates and spawns in a new hex with the given tile scene. Intended for usage directly from Godot.
`public std::vector< std::pair< int, int > > `[`get_neighbors`](#class_hex_grid_1a165798c133477dd9761cefad3022bae8)`(std::pair< int, int > center_hex)` | Gets the neighboring hexes.
`public godot::Array `[`get_neighbors_hex`](#class_hex_grid_1ad1d45b2d92369419570e59be2827318f)`(`[`HexTile`](#class_hex_tile)` * hex)` | Gets the neighboring hexes. Intended for usage directly from Godot.
`public std::vector< std::pair< int, int > > `[`get_diagonals`](#class_hex_grid_1af2cfc38a481a14bb59c8c6bb89abcc52)`(std::pair< int, int > center_hex)` | Gets the diagonal hexes.
`public godot::Array `[`get_diagonals_hex`](#class_hex_grid_1a6835e3cb12759e7eefff5d46d0bb26d7)`(`[`HexTile`](#class_hex_tile)` * hex)` | Gets the diagonal hexes. Intended for usage directly from Godot.
`enum `[`MirrorType`](#class_hex_grid_1a52ad2164e2a5c898348711dfc82451d8) | Enumerations for usage with the mirror hex methods.

## Members

#### `public virtual void `[`on_mouse_enter_tile`](#class_hex_grid_1a558e0b512a4647a5074e87c22adcb63d)`(int q,int r)` 

When implemented inside the gdscript, and with connect signals enabled in spawn hex, will be called whenver the mouse enters a tile.

#### Parameters
* `q` The q-coordinate of the tile entered. 

* `r` The r-coordinate of the tile entered.

#### `public virtual void `[`on_mouse_exit_tile`](#class_hex_grid_1a0c73b40ffe3089b897554b009767cc50)`(int q,int r)` 

When implemented inside the gdscript, and with connect signals enabled in spawn hex, will be called whenver the mouse exits a tile.

#### Parameters
* `q` The q-coordinate of the tile exited. 

* `r` The r-coordinate of the tile exited.

#### `public  `[`HexGrid`](#class_hex_grid_1acfd82bd2563b7548f6c9cecf75b57e84)`()` 

#### `public std::string `[`convert_cube_to_string`](#class_hex_grid_1ab4b3d593ad5cf24282685ac749c7d629)`(std::tuple< int, int, int > cube_hex)` 

Converts a given tuple into a string.

#### Parameters
* `cube_hex` The tuple containing cubic coordinates. 

#### Returns
std::string A string that takes the form of "q,r,s"

#### `public void `[`set_tile_size`](#class_hex_grid_1afc23b9fab3fc269c97306be6ed9551d8)`(float new_size)` 

Sets the tile size.

#### Parameters
* `new_size` Self-explanatory.

#### `public float `[`get_tile_size`](#class_hex_grid_1a28466b06f8bf7452be82a34de0e4665c)`()` 

Gets the tile size.

#### Returns
float The tile size.

#### `public void `[`set_max_size`](#class_hex_grid_1af2b153ae1b339bf22e4745a18b54d68f)`(int new_size)` 

Sets the max size of the grid.

#### Parameters
* `new_size` Self-explanatory.

#### `public int `[`get_max_size`](#class_hex_grid_1a2afe94c9e46dd9124f280d3db672e583)`()` 

Gets the max size of the grid.

#### Returns
int The size of the grid.

#### `public void `[`set_tile`](#class_hex_grid_1a5c520fcf97fd20c8a347296be7e05dda)`(const godot::Ref< godot::PackedScene > & new_scene)` 

Sets the default tile.

#### Parameters
* `new_scene` The scene to use as the tile, must be a [HexTile](#class_hex_tile) object.

#### `public godot::Ref< godot::PackedScene > `[`get_tile`](#class_hex_grid_1a1812e29347b1f606ecd5f33c224d3719)`()` 

Gets the current default tile.

#### Returns
godot::Ref<godot::PackedScene> The default tile.

#### `public `[`HexTile`](#class_hex_tile)` * `[`spawn_hex`](#class_hex_grid_1a9a9ffcf78286b07bcda2655532a6d10e)`(int q,int r,bool connect_mouse_signals,const godot::Ref< godot::PackedScene > & tile_to_spawn)` 

Spawns a tile at the designated coordinates, provided there is space in the grid and the coordinates are not occupied. NOTE: If you do enable connect mouse signals, you must implement on_mouse_enter_tile and on_mouse_exit_tile in your script.

#### Parameters
* `q` The q-coordinate to spawn the tile at. 

* `r` The r-coordinate to spawn the tile at. 

* `connect_mouse_signals` Whether or not to connect mouse signals. By default, this is true. 

* `tile_to_spawn` An optional custom tile. GDExtension doesn't support default parameters, but it can be null. 

#### Returns
HexTile* The spawned tile.

#### `public `[`HexTile`](#class_hex_tile)` * `[`get_hex`](#class_hex_grid_1a7b5e15e39c5057a4059e46bd32432729)`(int q,int r)` 

Gets the hex at the given coordinates, if it exists.

#### Parameters
* `q` The q-coordinate. 

* `r` The r-coordinate. 

#### Returns
HexTile* The requested hex if it exists, otherwise null.

#### `public std::pair< int, int > `[`axial_add`](#class_hex_grid_1a3b71c960c77b32b675952ed236ced03c)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` 

Adds two axial coordinates together, represented by pairs of integers.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
std::pair<int, int> The resulting hex from the pairing.

#### `public std::pair< int, int > `[`axial_subtract`](#class_hex_grid_1adb2a5e40557bfe3145f501693a664e8d)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` 

Subtracts the second hex from the first.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
std::pair<int,int> The resulting hex from the subtraction.

#### `public std::pair< int, int > `[`axial_scale`](#class_hex_grid_1a94a11f7c0274390daad65525a5e40c94)`(std::pair< int, int > hex,int factor)` 

Multiplies an axial coordinate by a factor.

#### Parameters
* `hex` The coordinates to multiply. 

* `factor` The amount to multiply by. 

#### Returns
std::pair<int, int> The result of the multiplication.

#### `public std::tuple< int, int, int > `[`cube_add`](#class_hex_grid_1a65fa71d53a9294b6925369535c0e5622)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` 

Adds two cubic coordinates together.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
std::tuple<int, int, int> The sum of the two hexes.

#### `public std::tuple< int, int, int > `[`cube_subtract`](#class_hex_grid_1a7d9fdcac0cde998798539a4eaa4903ed)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` 

Subtracts the second hex from the first.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
std::tuple<int, int, int> The resulting hex from the subtraction.

#### `public std::tuple< int, int, int > `[`axial_to_cube`](#class_hex_grid_1a3e584b636c315ece235b0137b6daabb8)`(std::pair< int, int > axial_hex)` 

Converts an axial coordinate into a cubic one.

#### Parameters
* `axial_hex` The axial coordinate. 

#### Returns
std::tuple<int, int, int> The corresponding cubic coordinate.

#### `public std::pair< int, int > `[`cube_to_axial`](#class_hex_grid_1ac2f30a927e2ce4aa1f15cb85e731829e)`(std::tuple< int, int, int > cube_hex)` 

Converts a cubic coordinate into an axial one.

#### Parameters
* `cube_hex` The cubic coordinate 

#### Returns
std::pair<int, int> The corresponding axial coordinate.

#### `public std::tuple< int, int, int > `[`cube_rotate`](#class_hex_grid_1a452b2f35ebc97fceefdf0e4b8de2f290)`(std::tuple< int, int, int > hex_to_rotate,std::tuple< int, int, int > center,bool clockwise)` 

Rotates a hex around a center 60'.

#### Parameters
* `hex_to_rotate` The hex to be rotated. 

* `center` The center to rotate around. 

* `clockwise` The direction to rotate in. True for clockwise, false for counter-clockwise. 

#### Returns
std::tuple<int, int, int> The rotated hex.

#### `public std::pair< int, int > `[`axial_rotate`](#class_hex_grid_1a0febd2c598afab355087c9ef6778e72f)`(std::pair< int, int > hex_to_rotate,std::pair< int, int > center,bool clockwise)` 

Rotates a hex around a center 60'.

#### Parameters
* `hex_to_rotate` The hex to be rotated. 

* `center` The center to rotate around. 

* `clockwise` The direction to rotate in. True for clockwise, false for counter-clockwise. 

#### Returns
std::pair<int, int> The rotated hex.

#### `public `[`HexTile`](#class_hex_tile)` * `[`rotate_hex`](#class_hex_grid_1acca5dfa1790d496008ad553dea800312)`(`[`HexTile`](#class_hex_tile)` * hex_to_rotate,`[`HexTile`](#class_hex_tile)` * center,int num_and_direction)` 

Rotates a hex around a center in 60' increments.

#### Parameters
* `hex_to_rotate` The hex to be rotated. 

* `center` The center to rotate around. 

* `num_and_direction` The amount and direction to rotate in. Positive is clockwise, negative is counter clockwise. 

#### Returns
HexTile* The rotated hex, if it exists. Null otherwise.

#### `public godot::Array `[`rotate_hex_array`](#class_hex_grid_1a74b3682199765cd5eda5017b58bbe346)`(godot::Array hex_array,`[`HexTile`](#class_hex_tile)` * center,int num_and_direction)` 

Rotates a hex array around a center in 60' increments. Intended for usage directly from Godot.

#### Parameters
* `hex_array` The array to be rotated. 

* `center` The center to rotate around. 

* `num_and_direction` 

#### Returns
godot::Array The rotated hex array. Some or all of the hexes may be null if they do not exist, and will be excluded from the array.

#### `public std::pair< int, int > `[`axial_round`](#class_hex_grid_1a1aa36c7c583a14fbfb22ff8def922cfe)`(std::pair< double, double > hex)` 

Rounds an axial coordinate defined by a pair of doubles into a pair of ints. Intended for usage directly from Godot.

#### Parameters
* `hex` The coordinate to be rounded. 

#### Returns
std::pair<int, int> The integer pair returned.

#### `public std::pair< int, int > `[`axial_mirror`](#class_hex_grid_1af2c430e8b7b024a08c67d01deb6a5f19)`(std::pair< int, int > hex,std::pair< int, int > origin,int mirror_type)` 

Mirrors a hex along an origin.

#### Parameters
* `hex` The hex to be mirrored. 

* `origin` The origin to mirror around. 

* `mirror_type` The type of mirroring to be done. Typically a MirrorType enum.

#### `public std::tuple< int, int, int > `[`cube_mirror`](#class_hex_grid_1ab98a3a7a4489617c77d956c9984e51d4)`(std::tuple< int, int, int > hex,std::tuple< int, int, int > center,int mirror_type)` 

Mirrors a hex along an origin.

#### Parameters
* `hex` The hex to be mirrored. 

* `origin` The origin to mirror around. 

* `mirror_type` The type of mirroring to be done. Typically a MirrorType enum.

#### `public `[`HexTile`](#class_hex_tile)` * `[`mirror_hex`](#class_hex_grid_1a7b6ba9c3ad37121dc76ee41a08639684)`(`[`HexTile`](#class_hex_tile)` * hex,`[`HexTile`](#class_hex_tile)` * origin,int mirror_type)` 

Mirrors a hex along an origin. Intended for usage directly from Godot.

#### Parameters
* `hex` The hex to be mirrored. 

* `origin` The origin to mirror around. 

* `mirror_type` the type of mirroring to be done. See enums for the types.

#### `public godot::Array `[`mirror_hex_array`](#class_hex_grid_1ae140b5781428652252019c716fc76f9d)`(godot::Array hex_array,`[`HexTile`](#class_hex_tile)` * origin,int mirror_type)` 

Mirrors hexes along an origin. Intended for usage directly from Godot.

#### Parameters
* `hex_array` The hexes to be mirrored. 

* `origin` The origin to mirror around. 

* `mirror_type` the type of mirroring to be done. See enums for the types.

#### `public std::tuple< int, int, int > `[`cube_negate_hex`](#class_hex_grid_1a76794565771a20a07cc80d66285db760)`(std::tuple< int, int, int > hex,std::tuple< int, int, int > center)` 

Negates a hex locally around a center.

#### Parameters
* `hex` The hex to be negated. 

* `center` The center to negate around. 

#### Returns
std::tuple<int,int,int> The negated hex.

#### `public `[`HexTile`](#class_hex_tile)` * `[`negate_hex_local`](#class_hex_grid_1ac6be9f3b4bf637352699d0b999321af6)`(`[`HexTile`](#class_hex_tile)` * hex,`[`HexTile`](#class_hex_tile)` * center)` 

Negates a hex locally around a center.

#### Parameters
* `hex` The hex to be negated. 

* `center` The center to negate around. 

#### Returns
HexTile* The negated hex.

#### `public std::tuple< int, int, int > `[`cube_round`](#class_hex_grid_1aecefa80ecd426f130ba2423381144f8b)`(std::tuple< double, double, double > cube_hex)` 

Rounds a cubic coordinate from a tuple of doubles to a tuple of integers.

#### Parameters
* `cube_hex` The coordinates to round. 

#### Returns
std::tuple<int, int, int> The rounded coordinates.

#### `public std::vector< std::pair< int, int > > `[`get_axial_line`](#class_hex_grid_1a481ce64e5e47d8494e24d5dcbf26f00d)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` 

Gets a line from one hex to another in axial coordinates.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
std::vector<std::pair<int, int>> A vector containing all the coordinates from the line.

#### `public std::vector< std::tuple< int, int, int > > `[`get_cube_line`](#class_hex_grid_1ac8f34f8a4a43129c5c5bd055b11f4d4c)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` 

Gets a line from one hex to another in cubic coordinates.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
std::vector<std::tuple<int, int, int>>

#### `public std::vector< std::tuple< int, int, int > > `[`get_cube_symmetric_line`](#class_hex_grid_1aa410de6b1c2c1b171778af536bbe33dd)`(std::tuple< int, int, int > hex_one,std::tuple< int, int, int > hex_two)` 

Gets a line from one hex to another in cubic coordinates. Mirrors around the y axis if the vector between the two hexes is negative.

#### Parameters
* `hex_one` The first hex. The order will matter for the resulting line. 

* `hex_two` The second hex. The order will matter for the resulting line. 

#### Returns
std::vector<std::tuple<int, int, int>> The resulting hex array.

#### `public godot::Array `[`get_line`](#class_hex_grid_1af9fe9340328da174db8c6f0f87c2dfc0)`(`[`HexTile`](#class_hex_tile)` * hex_one,`[`HexTile`](#class_hex_tile)` * hex_two,bool make_symmetric)` 

Gets a line between two hexes, returning both end points and the hexes between them.

#### Parameters
* `hex_one` The first hex to use as an starting point. If make_symmetric is true, the order will matter. 

* `hex_two` The second hex to use as an end point. 

* `make_symmetric` Forces the line to be symmetric when compared to another, but also makes which hex is the first affect the line. 

#### Returns
An array containing a line of between the two hexes, with both hexes included.

#### `public double `[`lerp`](#class_hex_grid_1a0e5003700a9771874d8af259b3430f44)`(double a,double b,double t)` 

A simple lerp function. Advances a to the value of b by the percentage of t.

#### Parameters
* `a` 

* `b` 

* `t` The percentage to lerp by. 

#### Returns
double The result of the lerp.

#### `public std::pair< double, double > `[`axial_lerp`](#class_hex_grid_1a4d9c55ab79bf360634ef7c9d733191a4)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two,double t)` 

Lerps the first hex towards the second hex by the percentage of t.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

* `t` The percentage to lerp by. 

#### Returns
std::pair<double, double> The result of the lerp, it is in fractional coordinates.

#### `public float `[`calculate_distance_axial`](#class_hex_grid_1a2f38d85e6f226473a787377e7e33f66e)`(std::pair< int, int > hex_one,std::pair< int, int > hex_two)` 

Calculates the distance between two axial coordinates.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
float The resulting distance as a float.

#### `public float `[`calculate_distance_hex`](#class_hex_grid_1a30122de4cd50b62ce04171cb49007785)`(`[`HexTile`](#class_hex_tile)` * tile1,`[`HexTile`](#class_hex_tile)` * tile2)` 

Calculates the distance between two hexes. Intended for usage directly from Godot.

#### Parameters
* `hex_one` The first hex. 

* `hex_two` The second hex. 

#### Returns
float The resulting distance as a float.

#### `public std::vector< std::pair< int, int > > `[`get_ring`](#class_hex_grid_1a6858c62414f1845488b157df86b87e30)`(int q,int r,int radius)` 

Calculates a ring of axial hexes.

#### Parameters
* `q` The origin q-coordinate. 

* `r` The origin r-coordinate. 

* `radius` The radius of the ring. Must be greater than zero if you want more than the original hex. 

#### Returns
std::vector<std::pair<int, int>> A vector containing the hexes of the ring.

#### `public godot::Array `[`get_ring_hex`](#class_hex_grid_1abe8fe2c5b2478991ec387cf638e77b3c)`(`[`HexTile`](#class_hex_tile)` * center,int radius)` 

Calculates a ring of hexes. Intended for usage directly from Godot.

#### Parameters
* `center` The center of the ring. 

* `radius` The radius of the ring, must be greater than zero. 

#### Returns
godot::Array An array containing a ring of hexes. Null hexes will be excluded.

#### `public std::vector< std::pair< int, int > > `[`get_spiral_ring`](#class_hex_grid_1aa7a553ab7962f2ff64ab021b8d3a6c99)`(int q,int r,int radius)` 

Calculates several rings of hexes, in a sort of inward spiral. This can be an efficient way to get a count of hexes within a radius. Intended for usage directly from Godot.

#### Parameters
* `q` The origin q-coordinate. 

* `r` The origin r-coordinate. 

* `radius` The radius of the last ring. Must be greater than zero if you want more than the original hex. 

#### Returns
std::vector<std::pair<int, int>> A vector containing the hexes of the ring.

#### `public godot::Array `[`get_spiral_ring_hex`](#class_hex_grid_1ad33a34417ab38c34c26c005d47159a61)`(`[`HexTile`](#class_hex_tile)` * center,int radius)` 

Calculates a spiral ring of hexes by calculating multiple rings up to the radius.

#### Parameters
* `center` The center of the ring. 

* `radius` The radius of the ring, must be greater than zero. 

#### Returns
godot::Array An array containing a ring of hexes. Null hexes will be excluded.

#### `public std::unordered_map< long, `[`HexTile`](#class_hex_tile)` * > `[`breadth_first_search`](#class_hex_grid_1a9674ff9e0c05b7c0f514633524878dec)`(std::pair< int, int > origin,std::unordered_map< long, `[`HexTile`](#class_hex_tile)` * > visited)` 

Searches outward in a breadth first search for every hex possible. Only stopped by those it has already visited.

#### Parameters
* `origin` The origin hex to start at. 

* `visited` The pre visited map. Hexes in this map will not be searched from, allowing a boundary to be defined. 

#### Returns
std::unordered_map<long, HexTile*> A map containing the hexes from the search plus the pre visited hexes. Will only include hexes defined in the tile map.

#### `public godot::Array `[`breadth_first_search_hex`](#class_hex_grid_1a6abbec4ece38e91fcecf512544e60bb7)`(`[`HexTile`](#class_hex_tile)` * origin,godot::Array pre_visited)` 

Searches outward in a breadth first search for every hex possible. Only stopped by those it has already visited. Intended for usage directly from Godot.

#### Parameters
* `origin` The origin hex to start at. 

* `pre_visited` The pre visited array. Hexes in this array will not be searched from, allowing a boundary to be defined. 

#### Returns
godot::Array An array containing the hexes from the search, plus the pre visited hexes. Will not contain null hexes.

#### `public void `[`delete_hex`](#class_hex_grid_1a9162d6762d44bbde11a2832c641c6ee9)`(int q,int r)` 

Deletes a hex at the given coordinates, if it exists. This calls queue free on the hex. Intended for usage directly from Godot.

#### Parameters
* `q` The q-coordinate to delete at. 

* `r` The r-coordinate to delete at.

#### `public `[`HexTile`](#class_hex_tile)` * `[`replace_hex`](#class_hex_grid_1a99c96f68fd78e705fb10f42b2e74ca6c)`(int q,int r,bool connect_mouse_signals,const godot::Ref< godot::PackedScene > & tile_to_replace_with)` 

Deletes the hex at the coordinates and spawns in a new hex with the given tile scene. Intended for usage directly from Godot.

#### Parameters
* `q` The q-coordinate to replace at. 

* `r` The r-coordinate to replace at. 

* `connect_mouse_signals` Whether or not to connect mouse signals. By default, this is true. 

* `tile_to_replace_with` The tile to replace this one with.

#### `public std::vector< std::pair< int, int > > `[`get_neighbors`](#class_hex_grid_1a165798c133477dd9761cefad3022bae8)`(std::pair< int, int > center_hex)` 

Gets the neighboring hexes.

#### Parameters
* `center_hex` the center hex to get neighbors from. 

#### Returns
std::vector<std::pair<int, int>> The neighboring hexes.

#### `public godot::Array `[`get_neighbors_hex`](#class_hex_grid_1ad1d45b2d92369419570e59be2827318f)`(`[`HexTile`](#class_hex_tile)` * hex)` 

Gets the neighboring hexes. Intended for usage directly from Godot.

#### Parameters
* `hex` the center hex to get neighbors from. 

#### Returns
std::vector<std::pair<int, int>> The neighboring hexes.

#### `public std::vector< std::pair< int, int > > `[`get_diagonals`](#class_hex_grid_1af2cfc38a481a14bb59c8c6bb89abcc52)`(std::pair< int, int > center_hex)` 

Gets the diagonal hexes.

#### Parameters
* `center_hex` the center hex to get diagonals from. 

#### Returns
std::vector<std::pair<int, int>> The diagonal hexes.

#### `public godot::Array `[`get_diagonals_hex`](#class_hex_grid_1a6835e3cb12759e7eefff5d46d0bb26d7)`(`[`HexTile`](#class_hex_tile)` * hex)` 

Gets the diagonal hexes. Intended for usage directly from Godot.

#### Parameters
* `hex` the center hex to get diagonals from. 

#### Returns
std::vector<std::pair<int, int>> The diagonal hexes.

#### `enum `[`MirrorType`](#class_hex_grid_1a52ad2164e2a5c898348711dfc82451d8) 

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
LOCAL_NEGATE            | Creates a vector starting at the center, negates it, and then recreates the original point using the vector.
MIRROR_Q            | Mirrors the hex across the q axis.
MIRROR_R            | Mirrors the hex across the r axis.
MIRROR_S            | Mirrors the hex across the s axis.
LOCAL_NEGATE_MIRROR_Q            | Creates a vector starting at the center, negates it, mirrors it over the q axis, and then recreates the original point using the vector.
LOCAL_NEGATE_MIRROR_R            | Creates a vector starting at the center, negates it, mirrors it over the r axis, and then recreates the original point using the vector.
LOCAL_NEGATE_MIRROR_S            | Creates a vector starting at the center, negates it, mirrors it over the s axis, and then recreates the original point using the vector.

Enumerations for usage with the mirror hex methods.

# class `HexTile` 

```
class HexTile
  : public godot::Area3D
```  

Holds coordinate information for usage by the [HexGrid](#class_hex_grid).

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public std::pair< int, int > `[`co_ords`](#class_hex_tile_1a7232c94e59040a3c9f0bd42f9ccac24c) | The co_ords. The first is the q-coordinate, while the second is the r-coordinate.
`public  `[`HexTile`](#class_hex_tile_1ac1628a47c7d825902146b094bd331055)`()` | Boring Constructor.
`public godot::Array `[`get_co_ords`](#class_hex_tile_1a55edc8fbab3914af9371ee8d2ca23385)`()` | The slow way of getting the coordinates.
`public void `[`set_co_ords`](#class_hex_tile_1a10aa5d2273178beb9014bc722d551c8d)`(int q,int r)` | Sets the coordinates of the hex directly. Generally you don't use this, since the hex has its coordinates set when it is spawned in.
`public int `[`get_q`](#class_hex_tile_1a20b3f589b068a076466fc2e5ae9f00c0)`()` | Quick and more readable way for getting the q-coordinate without having to call [get_co_ords()](#class_hex_tile_1a55edc8fbab3914af9371ee8d2ca23385)[0].
`public int `[`get_r`](#class_hex_tile_1ad0de6c7ac809eab488448b2d546b072d)`()` | Quick and more readable way for getting the r-coordinate without having to call [get_co_ords()](#class_hex_tile_1a55edc8fbab3914af9371ee8d2ca23385)[1].

## Members

#### `public std::pair< int, int > `[`co_ords`](#class_hex_tile_1a7232c94e59040a3c9f0bd42f9ccac24c) 

The co_ords. The first is the q-coordinate, while the second is the r-coordinate.

#### `public  `[`HexTile`](#class_hex_tile_1ac1628a47c7d825902146b094bd331055)`()` 

#### `public godot::Array `[`get_co_ords`](#class_hex_tile_1a55edc8fbab3914af9371ee8d2ca23385)`()` 

The slow way of getting the coordinates.

#### Returns
godot::Array An array containing q in index 0, and r in index 1.

#### `public void `[`set_co_ords`](#class_hex_tile_1a10aa5d2273178beb9014bc722d551c8d)`(int q,int r)` 

#### `public int `[`get_q`](#class_hex_tile_1a20b3f589b068a076466fc2e5ae9f00c0)`()` 

Quick and more readable way for getting the q-coordinate without having to call [get_co_ords()](#class_hex_tile_1a55edc8fbab3914af9371ee8d2ca23385)[0].

#### Returns
int The q-coordinate.

#### `public int `[`get_r`](#class_hex_tile_1ad0de6c7ac809eab488448b2d546b072d)`()` 

Quick and more readable way for getting the r-coordinate without having to call [get_co_ords()](#class_hex_tile_1a55edc8fbab3914af9371ee8d2ca23385)[1].

#### Returns
int The r-coordinate.

Generated by [Moxygen](https://sourcey.com/moxygen)