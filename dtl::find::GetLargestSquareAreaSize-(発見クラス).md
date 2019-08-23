### バージョン：0.4.13.0以降

[**`<DTL/Find/GetLargestSquareAreaSize.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Find/GetLargestSquareAreaSize.hpp)

```cpp
namespace dtl::find {
  template <typename T>
  class GetLargestSquareAreaSize;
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
#include <iostream>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 16>, 12> matrix{ {} };

	dtl::shape::CellularAutomatonIsland<shape_t>(1, 0, 2, 0.4).draw(matrix);

	std::cout << dtl::find::GetLargestSquareAreaSize<shape_t>(0).draw(matrix) << '\n';

	dtl::shape::Rect<shape_t>(dtl::find::GetLargestSquareArea<shape_t>(0).draw(matrix), 2).draw(matrix);

	dtl::console::OutputString<shape_t>("**", "//", "##").draw(matrix);

	return 0;
}
```

### 出力

```
25
********************************
******************//////////****
****//************////////////**
****////////********////********
**////////////**//****////////**
******//**//**//////////****//**
****//##########//////**********
**//**##########****************
**//**##########****************
******##########****************
******##########****************
********************************
```
