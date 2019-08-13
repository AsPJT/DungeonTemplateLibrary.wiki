### Select Language 🌐
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))

---

```cpp
// Array
template<typename Matrix_>
auto createArray(Matrix_&& matrix_, const std::size_t max_x_, const std::size_t max_y_) const noexcept;
```

# 概要

Matrixに描画する。

# 戻り値

戻り値の型は全てにおいて **引数として渡されたMatrixの型(`Matrix_`型)** である。

# 例外

投げない

# 計算量

基本的にはO(n^2)である。
※一部、例外がある。

# 例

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

### 出力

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