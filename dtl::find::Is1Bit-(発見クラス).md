### バージョン：0.4.13.0以降

[**`<DTL/Find/Is1Bit.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Find/Is1Bit.hpp)

```cpp
namespace dtl::find {
  template <typename T>
  class Is1Bit;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|可能✅|

# 例 (C++11)

```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>
#include <iostream>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 8>, 8> matrix{ {} };
	std::array<std::array<shape_t, 8>, 8> matrix2{ {} };

	dtl::shape::Rect<shape_t>(1).draw(matrix);
	std::cout << dtl::find::Is1Bit<shape_t>().draw(matrix) << '\n';

	dtl::shape::Reversi<shape_t>(1, 2).draw(matrix2);
	std::cout << dtl::find::Is1Bit<shape_t>().draw(matrix2) << '\n';

	return 0;
}
```

### 出力

```
1
0
```
