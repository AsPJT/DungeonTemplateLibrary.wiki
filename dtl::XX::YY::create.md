### Select Language 🌐
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::create)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::create-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))

---

```cpp
// (1) STL
template<typename Matrix_>
auto create(Matrix_&& matrix_) const noexcept;

// (2) LayerSTL
template<typename Matrix_>
auto create(Matrix_&& matrix_, const std::size_t layer_) const noexcept;

// (3) Normal
template<typename Matrix_>
auto create(Matrix_&& matrix_, const std::size_t max_x_, const std::size_t max_y_) const noexcept;

// (4) LayerNormal
template<typename Matrix_>
auto create(Matrix_&& matrix_, const std::size_t layer_, const std::size_t max_x_, const std::size_t max_y_) const noexcept;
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

### (1) STL

```cpp
#include <DTL.hpp>
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	std::array<std::array<shape_t, width>, height> matrix{ {} };

	auto&& catch_matrix{ dtl::shape::Border<shape_t>(1).create(matrix) };

	dtl::console::OutputString<shape_t>("//", "##").create(catch_matrix);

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

### (2) LayerSTL

```cpp
#include <DTL.hpp>
#include <cstddef>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };
	constexpr std::size_t layer_max{ 2 };
	constexpr std::size_t create_layer{ 1 };

	std::array<std::array<std::array<shape_t, layer_max>, width>, height> matrix{ {} };

	auto&& catch_matrix{ dtl::shape::Border<shape_t>(1).create(matrix, create_layer) };

	dtl::console::OutputString<shape_t>("//", "##").create(catch_matrix, create_layer);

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

### (3) Normal

```cpp
#include <DTL.hpp>
#include <cstddef>
#include <cstdint>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };

	shape_t matrix[height][width]{};

	auto&& catch_matrix{ dtl::shape::Border<shape_t>(1).create(matrix, width, height) };

	dtl::console::OutputString<shape_t>("//", "##").create(catch_matrix, width, height);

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

### (4) LayerNormal

```cpp
#include <DTL.hpp>
#include <cstddef>
#include <cstdint>

int main() {

	using shape_t = std::uint_fast8_t;
	constexpr std::size_t width{ 16 };
	constexpr std::size_t height{ 8 };
	constexpr std::size_t layer_max{ 2 };
	constexpr std::size_t create_layer{ 1 };

	shape_t matrix[height][width][layer_max]{};

	auto&& catch_matrix{ dtl::shape::Border<shape_t>(1).create(matrix, create_layer, width, height) };

	dtl::console::OutputString<shape_t>("//", "##").create(catch_matrix, create_layer, width, height);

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