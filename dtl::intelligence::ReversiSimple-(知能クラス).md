### バージョン：0.4.13.0以降

[**`<DTL/Intelligence/ReversiSimple.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Intelligence/ReversiSimple.hpp)

```cpp
namespace dtl::intelligence {
  template <typename T>
  class ReversiSimple;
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
	std::array<std::array<shape_t, 8>, 8> matrix{ {} };

	dtl::shape::Reversi<shape_t>(1, 2).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputString<shape_t>("//", "##", "%%").draw(matrix);

	dtl::intelligence::ReversiSimple<shape_t>(1, 2, 0).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputString<shape_t>("//", "##", "%%").draw(matrix);

	return 0;
}
```

### 出力

```
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,2,1,0,0,0,
0,0,0,1,2,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
////////////////
////////////////
////////////////
//////%%##//////
//////##%%//////
////////////////
////////////////
////////////////
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,1,0,0,0,0,
0,0,0,1,1,0,0,0,
0,0,0,1,2,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
0,0,0,0,0,0,0,0,
////////////////
////////////////
//////##////////
//////####//////
//////##%%//////
////////////////
////////////////
////////////////
```
