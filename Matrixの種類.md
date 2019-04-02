# STL系

ソースコード
```cpp
#include "DTL.hpp"
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using dtl::shape::Border;
	using dtl::console::OutputStringU8;

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	std::array<std::array<shape_t, width>, height> matrix{ {} };

	dtl::shape::Border<shape_t>(1).draw(matrix);

	dtl::console::OutputStringBool<shape_t>("#","/").draw(matrix);

}
```
出力結果
```
################
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
################
```

# レイヤーSTL系

ソースコード
```cpp
#include "DTL.hpp"
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using dtl::shape::Border;
	using dtl::console::OutputStringU8;

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };
	constexpr std::size_t layer_max{ 2 };
	constexpr std::size_t draw_layer{ 1 };

	std::array<std::array<std::array<shape_t, layer_max>, width>, height> matrix{ {} };

	dtl::shape::Border<shape_t>(1).draw(matrix, draw_layer);

	dtl::console::OutputStringBool<shape_t>("#", "/").draw(matrix, draw_layer);

}
```
出力結果
```
################
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
################
```

# 生配列系

ソースコード
```cpp
#include "DTL.hpp"
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using dtl::shape::Border;
	using dtl::console::OutputStringU8;

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	shape_t matrix[height][width]{};

	dtl::shape::Border<shape_t>(1).draw(matrix, width, height);

	dtl::console::OutputStringBool<shape_t>("#", "/").draw(matrix, width, height);

}
```
出力結果
```
################
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
################
```

# レイヤー生配列系

ソースコード
```cpp
#include "DTL.hpp"
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using dtl::shape::Border;
	using dtl::console::OutputStringU8;

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };
	constexpr std::size_t layer_max{ 2 };
	constexpr std::size_t draw_layer{ 1 };

	shape_t matrix[height][width][layer_max]{};

	dtl::shape::Border<shape_t>(1).draw(matrix, draw_layer, width, height);

	dtl::console::OutputStringBool<shape_t>("#", "/").draw(matrix, draw_layer, width, height);

}
```
出力結果
```
################
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
################
```

# 一次元配列系

ソースコード
```
#include "DTL.hpp"
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using dtl::shape::Border;
	using dtl::console::OutputStringU8;

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	shape_t matrix[height*width]{};

	dtl::shape::Border<shape_t>(1).drawArray(matrix, width, height);

	dtl::console::OutputStringBool<shape_t>("#", "/").drawArray(matrix, width, height);

}
```
出力結果
```
################
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
#//////////////#
################
```