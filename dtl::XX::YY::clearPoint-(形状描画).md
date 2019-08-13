### Select Language 🌐
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPoint)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))

---

```cpp
constexpr auto clearPoint() noexcept;
```

# 概要

描画始点座標(X,Y)を消去する。

# 戻り値

戻り値の型は **`当クラスの参照値`** である。

# 例外

投げない

# 計算量

定数時間

# 例

```cpp
#include <DTL.hpp>
#include <iostream>
#include <cstddef>
#include <cstdint>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	shape_t matrix[height * width]{};

	dtl::shape::Border<shape_t> border(1);

	border.setPoint(5, 3);
	border.clearPoint().drawArray(matrix, width, height);

	std::cout << "PointX:" << border.getPointX() << '\n';
	std::cout << "PointY:" << border.getPointY() << '\n';

	dtl::console::OutputNumber<shape_t>(",").drawArray(matrix, width, height);
	dtl::console::OutputString<shape_t>("//", "##").drawArray(matrix, width, height);

	return 0;
}
```

### 出力

```
PointX:0
PointY:0
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,
1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,
1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,
1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,
1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,
1,0,0,0,0,0,0,0,0,0,0,0,0,0,0,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
################################
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
################################
```