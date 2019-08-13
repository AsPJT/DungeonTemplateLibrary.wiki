### Select Language 🌐
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointX)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))

---

```cpp
constexpr auto setPointX(const std::size_t point_x_) noexcept;
```

# Overview

Set the drawing start point coordinate X.

# Return Value

The return type is a reference value of this class.

# Exception

Don't throw exception.

# Computational Complexity

Constant time.

# Example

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

	border.setPointX(5).drawArray(matrix, width, height);

	std::cout << "PointX:" << border.getPointX() << '\n';

	dtl::console::OutputNumber<shape_t>(",").drawArray(matrix, width, height);
	dtl::console::OutputString<shape_t>("//", "##").drawArray(matrix, width, height);

	return 0;
}
```

### Output

```
PointX:5
0,0,0,0,0,1,1,1,1,1,1,1,1,1,1,1,
0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1,
0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1,
0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1,
0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1,
0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1,
0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,1,
0,0,0,0,0,1,1,1,1,1,1,1,1,1,1,1,
//////////######################
//////////##//////////////////##
//////////##//////////////////##
//////////##//////////////////##
//////////##//////////////////##
//////////##//////////////////##
//////////##//////////////////##
//////////######################
```