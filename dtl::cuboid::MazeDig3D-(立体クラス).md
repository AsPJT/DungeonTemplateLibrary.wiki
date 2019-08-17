### バージョン：0.4.8.0以降

[**`<DTL/Cuboid/MazeDig3D.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Cuboid/MazeDig3D.hpp)

```cpp
namespace dtl::cuboid {
  template <typename T>
  class MazeDig3D;
}
```

※ **`T`** は1bit以上の型


# 例 (C++11)

```cpp
#include <DTL.hpp>
#include <array>
#include <bitset>

int main() {

	std::array<std::array<std::bitset<32>, 32>, 32> matrix{ {} };
	dtl::MazeDig3D<bool>(1, 0).draw(matrix);

	dtl::storage::FileSandboxOBJ_3D<bool>("sandbox_3d.obj").draw(matrix);

}
```

### 出力

![maze3d](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Cuboid/maze3d.png)

# 関連項目

[**dtl::shape::MazeDig**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::MazeDig-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))