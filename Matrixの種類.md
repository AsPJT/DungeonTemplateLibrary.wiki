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

	dtl::shape::Border<shape_t>(1).draw(matrix); //STL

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