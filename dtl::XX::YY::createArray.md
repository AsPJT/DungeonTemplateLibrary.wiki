### Select Language 🌐
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))

---

```cpp
// Array
template<typename Matrix_>
auto createArray(Matrix_&& matrix_, const std::size_t max_x_, const std::size_t max_y_) const noexcept;
```

# Overview

Draw on Matrix.

# Return Value

The return type is Matrix type of argument.

# Exception

Don't throw exception.

# Computational Complexity

O(n^2).
* Some are O(n).

# Example

```cpp
#include <DTL.hpp>
#include <cstddef>
#include <cstdint>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	shape_t matrix[height * width]{};

	auto&& catch_matrix{ dtl::shape::Border<shape_t>(1).createArray(matrix, width, height) };

	dtl::console::OutputString<shape_t>("//", "##").createArray(catch_matrix, width, height);

	return 0;
}
```

### Output

```
################################
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
##////////////////////////////##
################################
```