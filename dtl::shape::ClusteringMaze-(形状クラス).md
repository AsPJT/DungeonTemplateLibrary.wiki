### バージョン：0.4.13.0以降

[**`<DTL/Shape/ClusteringMaze.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/ClusteringMaze.hpp)

```cpp
// v0.4.13.0
namespace dtl::shape {
  template <typename T>
  class ClusteringMaze;
}

// v0.4.14.0 -
namespace dtl::shape {
  template <typename T, typename Random_Engine = DTL_RANDOM_DEFAULT_RANDOM>
  class ClusteringMaze;
}
```

※ **`T`** は1bit以上の型

※ [**`Random_Engine`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/Random_Engine-(%E4%B9%B1%E6%95%B0%E7%94%9F%E6%88%90%E3%82%AF%E3%83%A9%E3%82%B9))は乱数生成クラス
(デフォルトで[**`DTL_RANDOM_DEFAULT_RANDOM`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/DTL_RANDOM_DEFAULT_RANDOM-(%E4%B9%B1%E6%95%B0%E3%83%9E%E3%82%AF%E3%83%AD))が入っている)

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

	dtl::shape::ClusteringMaze<shape_t>(1).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputStringBool<shape_t>("//", "##").draw(matrix);

	return 0;
}
```
### 出力
```
0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
0,1,1,1,1,1,0,1,0,1,0,1,0,1,1,1,0,1,0,1,0,
0,1,0,0,0,0,0,1,0,1,0,1,0,1,0,0,0,1,0,1,0,
0,1,1,1,0,1,0,1,1,1,0,1,1,1,1,1,1,1,1,1,0,
0,1,0,0,0,1,0,1,0,1,0,0,0,0,0,0,0,1,0,0,0,
0,1,1,1,1,1,1,1,0,1,0,1,0,1,1,1,1,1,0,1,0,
0,1,0,1,0,1,0,1,0,0,0,1,0,1,0,0,0,1,0,1,0,
0,1,0,1,0,1,0,1,0,1,1,1,0,1,0,1,1,1,1,1,0,
0,1,0,1,0,0,0,1,0,0,0,1,0,0,0,1,0,0,0,0,0,
0,1,0,1,1,1,0,1,1,1,1,1,1,1,1,1,0,1,1,1,0,
0,0,0,1,0,0,0,1,0,0,0,0,0,1,0,0,0,1,0,0,0,
0,1,1,1,0,1,1,1,1,1,1,1,0,1,0,1,0,1,0,1,0,
0,0,0,0,0,0,0,0,0,1,0,1,0,1,0,1,0,1,0,1,0,
0,1,1,1,1,1,1,1,1,1,0,1,0,1,1,1,1,1,1,1,0,
0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,
##########################################
##//////////##//##//##//##//////##//##//##
##//##########//##//##//##//######//##//##
##//////##//##//////##//////////////////##
##//######//##//##//##############//######
##//////////////##//##//##//////////##//##
##//##//##//##//######//##//######//##//##
##//##//##//##//##//////##//##//////////##
##//##//######//######//######//##########
##//##//////##//////////////////##//////##
######//######//##########//######//######
##//////##//////////////##//##//##//##//##
##################//##//##//##//##//##//##
##//////////////////##//##//////////////##
##########################################
```

# 画像

![ClusteringMaze](https://Kasugaccho.github.io/DungeonPicture/Picture/Dungeon/cm256.gif)

# 関連項目

[**dtl::shape::MazeDig**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeDig-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::cuboid::ClusteringMaze3D**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::cuboid::MazeDig3D-(%E7%AB%8B%E4%BD%93%E3%82%AF%E3%83%A9%E3%82%B9))