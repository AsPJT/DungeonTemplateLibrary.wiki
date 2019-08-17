### バージョン：0.4.3.1以降

[**`<DTL/Shape/MazeDig.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/MazeDig.hpp)

```cpp
namespace dtl::shape {
  template <typename T>
  class MazeDig;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|不可|

# 例 (C++11)

```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 21>, 15> matrix{ {} };

	dtl::shape::MazeDig<shape_t>(1, 0).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputStringBool<shape_t>("//", "##").draw(matrix);

	return 0;
}
```
### 出力
```
0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
0,1,0,1,1,1,1,1,1,1,1,1,0,1,1,1,0,1,1,1,0,
0,1,0,0,0,0,0,1,0,0,0,1,0,1,0,1,0,1,0,0,0,
0,1,1,1,0,1,0,1,0,1,0,1,1,1,0,1,1,1,1,1,0,
0,0,0,1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,1,0,
0,1,1,1,0,1,1,1,0,1,1,1,1,1,0,1,1,1,0,1,0,
0,1,0,0,0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,
0,1,1,1,1,1,1,1,1,1,0,1,1,1,0,1,0,1,0,1,0,
0,1,0,0,0,0,0,1,0,1,0,1,0,0,0,1,0,1,0,1,0,
0,1,0,1,1,1,0,1,0,1,1,1,1,1,1,1,0,1,1,1,0,
0,1,0,1,0,1,0,1,0,0,0,0,0,0,0,0,0,0,0,0,0,
0,1,1,1,0,1,0,1,0,1,1,1,0,1,1,1,1,1,0,1,0,
0,0,0,1,0,1,0,0,0,1,0,1,0,1,0,0,0,1,0,1,0,
0,1,1,1,0,1,1,1,1,1,0,1,1,1,0,1,1,1,1,1,0,
0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
##########################################
##//##//////////////////##//////##//////##
##//##########//######//##//##//##//######
##//////##//##//##//##//////##//////////##
######//##//##//##//##################//##
##//////##//////##//////////##//////##//##
##//######################//##//##//##//##
##//////////////////##//////##//##//##//##
##//##########//##//##//######//##//##//##
##//##//////##//##//////////////##//////##
##//##//##//##//##########################
##//////##//##//##//////##//////////##//##
######//##//######//##//##//######//##//##
##//////##//////////##//////##//////////##
##########################################
```

# 画像

![maze_dig](https://Kasugaccho.github.io/DungeonPicture/Picture/2D/random/MD_1.gif)
![maze_dig_3d](https://Kasugaccho.github.io/DungeonPicture/Picture/3D/maze_dig.png)

# 関連項目

[**dtl::shape::ClusteringMaze**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::ClusteringMaze-(形状クラス))

[**dtl::cuboid::MazeDig3D**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::cuboid::MazeDig3D-(%E7%AB%8B%E4%BD%93%E3%82%AF%E3%83%A9%E3%82%B9))