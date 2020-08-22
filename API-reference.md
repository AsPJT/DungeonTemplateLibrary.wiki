# API reference

[📜**DungeonTemplateLibarary Unity Version's Api Reference Link is Here.**](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/API-reference)

## Meaning of emoji

|Emoji|Meaning|
|:---|:---|
|✅|Included in v0.4.X.|
|🔀|Random SEED can be specified.|
|💡|Supports new standards.|
|♻️|Compatible with Unity.|

## [Type] Terrain Generation🌏

### [CellularAutomatonMixIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::CellularAutomatonMixIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::CellularAutomatonMixIsland<shape_t>(loop_num, sea_value, land_value...).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|sea_value|Sea|Blue|
|land_value...|(Biome)|

[![ri](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/CAMI.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::CellularAutomatonMixIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [CellularAutomatonIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::CellularAutomatonIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::CellularAutomatonIsland<shape_t>(land_value, sea_value, loop_num, probability).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|empty_value|Sea|Blue|
|land_value|Land|Green|

[![ri](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/CAI.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::CellularAutomatonIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [FractalLoopIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::FractalLoopIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::FractalLoopIsland<shape_t>(min_value, altitude, add_altitude).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_value_ ~ (altitude+add_altitude)|

[![FI1](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/FLI_NEW256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::FractalLoopIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![fi3d](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/3D/fli.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::FractalLoopIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [FractalIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::FractalIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::FractalIsland<shape_t>(min_value, altitude, add_altitude).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_value_ ~ (altitude+add_altitude)|

[![chunk](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/FI2.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::FractalIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [DiamondSquareAverageIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DiamondSquareAverageIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::DiamondSquareAverageIsland<shape_t>(min_value, altitude, add_altitude).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_value_ ~ (altitude+add_altitude)|

[![sdsai](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/DSAI256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DiamondSquareAverageIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![dsai](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/3D/diamond_sqare_ai.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DiamondSquareAverageIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [DiamondSquareAverageCornerIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DiamondSquareAverageCornerIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::DiamondSquareAverageCornerIsland<shape_t>(min_value, altitude, add_altitude).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_value_ ~ (altitude+add_altitude)|

[![sdsai](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/DSAIC.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DiamondSquareAverageCornerIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [SimpleVoronoiIsland✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleVoronoiIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::SimpleVoronoiIsland<shape_t>(voronoi_num, probability, land_value, sea_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|sea_value|Sea|Blue|
|land_value|Land|Green|

[![voronoi](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/VIB.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleVoronoiIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [PerlinIsland✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::PerlinIsland<shape_t>(frequency, octaves, max_height, min_height).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_height ~ max_height|

[![pib](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/PIB256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9)) 
 [![pi_ue4](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/UE4/pi340.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![wm](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/WorldMap/PixelArt/256_2.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))


### [PerlinLoopIsland✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinLoopIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::PerlinLoopIsland<shape_t>(frequency, octaves, max_height, min_height).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_height ~ max_height|

[![pib](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/plib256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinLoopIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))



### [PerlinSolitaryIsland✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinSolitaryIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::PerlinSolitaryIsland<shape_t>(truncated_proportion_, mountain_proportion_, frequency, octaves, max_height, min_height).draw(matrix, width, height);
```

|Height Value|
|:---:|
|min_height ~ max_height|

[![psi](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Terrain/perlin_solitary_island_256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinSolitaryIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
 [![psi_ue4](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/UE4/psi340_2.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinSolitaryIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![wm](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/WorldMap/PixelArt/256_1.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/RPG-World-Map)
[![rpg3d](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Planet/rpg3d256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinSolitaryIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

---

## [Type] Dungeon Generation🌏

### [RogueLike✅🔀💡♻️](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

|Sample Value|Name|Image Color|
|:---:|:---|:---|
|0|Outside Wall|Blue|
|1|Inside Wall|White|
|2|Room|Green|
|3|Entrance|Black|
|4|Way|Yellow|

[![rl1](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/random/rls.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [SimpleRogueLike✅🔀💡♻️](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleRogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::SimpleRogueLike<shape_t>(room_value, road_value, division_min, division_rand, room_min_x, room_rand, room_min_y, room_rand).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Wall|Black|
|room_value|Empty|White|
|road_value|Empty|White|

[![STL1](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/random/SRL_1.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleRogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![srl3d](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/3D/simple_roguelike.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleRogueLike-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [MazeDig✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeDig-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::MazeDig<shape_t>(empty_value, wall_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|wall_value|Wall|Blue|
|empty_value|Empty|White|

[![maze_dig](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/random/MD_1.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeDig-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![maze_dig_3d](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/3D/maze_dig.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeDig-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [MazeBar✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeBar-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::MazeBar<shape_t>(empty_value, wall_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|wall_value|Wall|Blue|
|empty_value|Empty|White|

[![maze_bar](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Dungeon/mb256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeBar-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [ClusteringMaze✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::ClusteringMaze-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::ClusteringMaze<shape_t>(road_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
||Wall|Blue|
|road_value|Empty|White|

[![ClusteringMaze](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Dungeon/cm256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::ClusteringMaze-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

---

## [Type] Common Generation🌏

### [Rect✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect)
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::Rect<shape_t>(rect_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|rect_value|Rect|Black|

[![di](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/dungeon_init.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [Border✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Border-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::Border<shape_t>(border_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|border_value|Border|Black|

[![db](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/dungeon_border.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Border-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))
[![border](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/3D/border.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Border-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [BorderOdd✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::BorderOdd-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::BorderOdd<shape_t>(border_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|border_value|Border|Black|

[![bo](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/dungeon_border_odd.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::BorderOdd-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [PointGrid✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGrid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::PointGrid<shape_t>(point_grid_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|point_grid_value|PointGrid|Black|

[![pg](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/point_grid.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGrid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [PointGridWithBorder✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGridWithBorder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::PointGridWithBorder<shape_t>(point_grid_value, border_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|point_grid_value|PointGrid|Black|
|border_value|Border|Black|

[![pgf](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/point_grid_field.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGridWithBorder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [PointGridAndSomeBlocksWithBorder✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGridAndSomeBlocksWithBorder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::PointGridAndSomeBlocksWithBorder<shape_t>(point_grid_value, border_value, block_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|point_grid_value|PointGrid|Black|
|border_value|Border|Black|
|block_value|Block|Red|

[![pgfpb](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/random/point_grid_field_put_block.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGridAndSomeBlocksWithBorder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [WhiteNoise✅🔀💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::WhiteNoise-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::WhiteNoise<shape_t>(noise_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|noise_value|Noise|Black|

[![wn](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Noise/wn256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::WhiteNoise-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [RandomRect✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RandomRect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::RandomRect<shape_t>(noise_value, probability).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|default_value|Empty|White|
|noise_value|Noise|Black|

[![rr](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Noise/rr256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RandomRect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [RandomVoronoi✅](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RandomVoronoi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::RandomVoronoi<shape_t>(voronoi_num, probability, true_value, false_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|false_value|FALSE|White|
|true_value|TRUE|Black|

[![rv](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Noise/rv256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RandomVoronoi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [AscendingOrder✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::AscendingOrder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::AscendingOrder<shape_t>(start_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|start_value|Start Value|Black|
||End Value|White|

[![ao](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Normal/ao.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::AscendingOrder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [AscendingOrder2✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::AscendingOrder2-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::AscendingOrder2<shape_t>(start_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|start_value|Start Value|Black|
||End Value|White|

[![ao2](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Normal/ao2.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::AscendingOrder2-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [SimplePyramid✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimplePyramid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::SimplePyramid<shape_t>(max_value, min_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|max_value|Max Value|White|
|min_value|Min Value|Black|

[![sp](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Normal/sp256.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimplePyramid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [SimpleTruncatedSquarePyramid✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleTruncatedSquarePyramid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::SimpleTruncatedSquarePyramid<shape_t>(truncated_value, max_value, min_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|max_value|Max Value|White|
|min_value|Min Value|Black|

[![stsp](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Normal/stsp256.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::SimpleTruncatedSquarePyramid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [StarLine✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::StarLine-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::shape::StarLine<shape_t>(draw_value, x, y, r, angle).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|||White|
|draw_value|Draw Value|Blue|

[![StarLine](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Normal/sl256.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::StarLine-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

---

## [Type] BoardGame Generation🌏

### [Reversi✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Reversi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

|Sample Value|Name|Image Color|
|:---:|:---|:---|
|0|Empty|Green|
|1|White|White|
|2|Black|Black|

[![re](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/reversi.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Reversi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

[![re32](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/random/reversi_32.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Reversi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [Shogi✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Shogi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

|Sample Value|Name|Image Color|
|:---:|:---|:---|
|0|Empty|Yellow|
|(1~)|(Type)|Black|

[![shogi](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Board/Shogi.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Shogi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [DobutsuShogi✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DobutsuShogi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

|Sample Value|Name|Image Color|
|:---:|:---|:---|
|0|Empty|Yellow|
|(1~)|(Type)|Black|

[![DobutsuShogi](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Board/DobutsuShogi.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::DobutsuShogi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

### [Chess](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Chess-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

|Sample Value|Name|
|:---:|:---|
|0|Empty|
|1|White King|
|2|Black King|
|3|White Queen|
|4|Black Queen|
|5|White Bishop|
|6|Black Bishop|
|7|White Knight|
|8|Black Knight|
|9|White Rook|
|10|Black Rook|
|11|White Pawn|
|12|Black Pawn|

[![chess](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/2D/fixed/chess.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Chess-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

---

## [Type] Find🔍

### [GetLargestRectArea✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::find::GetLargestRectArea-(%E7%99%BA%E8%A6%8B%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::find::GetLargestRectArea<shape_t>(find_value).draw(matrix, width, height);
```

|Value Name|Name|Image Color|
|:---:|:---|:---|
|find_value|Find|Gray|
||LargestRectArea|Black|

[![GLRA](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Find/GLRA.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::find::GetLargestRectArea-(%E7%99%BA%E8%A6%8B%E3%82%AF%E3%83%A9%E3%82%B9))

---

## [Type] Paint🎨

### [Bucket✅💡](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::retouch::Bucket-(%E4%BF%AE%E6%AD%A3%E3%82%AF%E3%83%A9%E3%82%B9))

```cpp
dtl::retouch::Bucket<shape_t>(fill_value, start_x, start_y).draw(matrix, width, height);
```

[![bucket](https://raw.githubusercontent.com/Kasugaccho/DungeonPicture/master/Picture/Paint/bucket.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::retouch::Bucket-(%E4%BF%AE%E6%AD%A3%E3%82%AF%E3%83%A9%E3%82%B9))