### バージョン：0.4.5.0以降

[**`<DTL/Shape/WhiteNoise.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/WhiteNoise.hpp)

```cpp
namespace dtl::shape {
  template <typename T>
  class WhiteNoise;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|不可 (-v0.4.10) / 可能✅(v0.4.11-)|

# 例 (C++11)

```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 16>, 12> matrix{ {} };

	dtl::shape::WhiteNoise<shape_t>(1).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputStringBool<shape_t>("//", "##").draw(matrix);

	return 0;
}
```
### 出力
```
0,1,0,0,1,0,0,1,0,0,0,1,1,1,1,1,
1,1,0,0,0,0,1,1,0,0,1,1,0,1,0,0,
1,0,0,1,0,1,1,1,1,1,1,0,0,1,0,1,
1,1,0,0,1,1,0,0,0,1,0,0,0,0,1,0,
1,1,0,0,0,0,0,1,1,0,0,1,1,0,0,1,
0,0,0,1,0,1,0,0,1,0,1,0,0,0,1,0,
0,1,1,1,1,0,1,1,1,1,0,0,0,1,1,0,
1,0,1,0,1,1,0,1,1,0,0,1,0,0,0,0,
1,1,0,1,0,1,0,0,1,1,1,1,1,1,0,1,
0,0,0,1,1,0,1,0,0,0,1,1,0,0,0,1,
0,0,0,1,1,0,1,0,1,1,0,1,1,1,1,0,
0,0,1,1,1,1,1,0,0,1,1,1,1,1,0,1,
##//####//####//######//////////
////########////####////##//####
//####//##////////////####//##//
////####////######//########//##
////##########////####////####//
######//##//####//##//######//##
##////////##////////######////##
//##//##////##////####//########
////##//##//####////////////##//
######////##//######////######//
######////##//##////##////////##
####//////////####//////////##//
```

# 画像

![wn](https://Kasugaccho.github.io/DungeonPicture/Picture/Noise/wn256.gif)

# 関連項目

[**dtl::shape::RandomRect**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::RandomRect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))