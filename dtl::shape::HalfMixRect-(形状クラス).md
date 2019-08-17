### バージョン：0.4.0.0以降

[**`<DTL/Shape/HalfMixRect.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/HalfMixRect.hpp)

```cpp
namespace dtl::shape {
  template <typename T>
  class HalfMixRect;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|可能✅|

# 例 (C++14)
```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 16>, 12> matrix{ {} };

	dtl::shape::HalfMixRect<shape_t>(0, 1, 2, 3, 4, 5).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputString<shape_t>("AA", "BB", "CC", "DD", "EE", "FF").draw(matrix);

	return 0;
}
```
### 出力
```
0,0,1,0,1,5,4,0,0,5,0,2,0,2,0,5,
5,0,4,0,0,0,0,0,5,0,3,3,1,2,0,0,
0,0,3,0,1,5,2,0,0,0,0,0,2,0,5,3,
1,5,0,5,0,5,3,2,0,0,0,0,2,2,0,5,
0,0,0,1,1,0,0,0,5,1,0,0,1,3,3,5,
1,0,0,0,0,0,5,0,0,0,2,0,0,0,1,4,
0,0,0,0,5,0,0,1,0,5,0,3,0,0,3,1,
0,0,3,0,0,5,0,0,0,4,1,0,3,4,0,0,
0,0,0,3,4,4,0,2,0,2,0,0,1,5,0,0,
0,0,1,5,0,2,0,4,0,0,0,0,5,0,4,5,
5,4,0,1,0,1,0,2,0,0,4,3,5,4,0,0,
0,3,0,0,1,3,3,0,0,3,0,0,0,0,0,0,
AAAABBAABBFFEEAAAAFFAACCAACCAAFF
FFAAEEAAAAAAAAAAFFAADDDDBBCCAAAA
AAAADDAABBFFCCAAAAAAAAAACCAAFFDD
BBFFAAFFAAFFDDCCAAAAAAAACCCCAAFF
AAAAAABBBBAAAAAAFFBBAAAABBDDDDFF
BBAAAAAAAAAAFFAAAAAACCAAAAAABBEE
AAAAAAAAFFAAAABBAAFFAADDAAAADDBB
AAAADDAAAAFFAAAAAAEEBBAADDEEAAAA
AAAAAADDEEEEAACCAACCAAAABBFFAAAA
AAAABBFFAACCAAEEAAAAAAAAFFAAEEFF
FFEEAABBAABBAACCAAAAEEDDFFEEAAAA
AADDAAAABBDDDDAAAADDAAAAAAAAAAAA
```

# 画像

なし

# 関連項目

[**dtl::shape::MixRect**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MixRect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))