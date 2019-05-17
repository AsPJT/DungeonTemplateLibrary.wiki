### バージョン：0.4.5.0以降

**`<DTL/Storage/FilePNG.hpp>`**

```cpp
namespace dtl::storage {
  template <typename T>
  class FilePNG;
}
```

※ **`T`** は1bit以上の型

# 概要

`FilePNG`とは **"PNG形式の画像ファイルを出力する"** 機能を持つクラスである。

当機能は **`<DTL.hpp>`** ヘッダには含まれない。

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|不可|

# 例 (C++11)

```cpp
#include <DTL.hpp>
#include <DTL/ImageWrite.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 256>, 256> matrix{ {} };

	dtl::CellularAutomatonMixIsland<shape_t>(200, 0, 1, 2, 3, 4).draw(matrix);

	dtl::storage::FilePNG<shape_t>("file_sample.png", 3).write(matrix, [](const shape_t value, unsigned char* const color) {
		switch (value) {
		case 0:
			color[0] = 41;
			color[1] = 40;
			color[2] = 159;
			break;
		case 1:
			color[0] = 101;
			color[1] = 163;
			color[2] = 56;
			break;
		case 2:
			color[0] = 223;
			color[1] = 203;
			color[2] = 140;
			break;
		case 3:
			color[0] = 9;
			color[1] = 100;
			color[2] = 5;
			break;
		case 4:
			color[0] = 164;
			color[1] = 143;
			color[2] = 50;
			break;
		}
		});

	return 0;
}
```

### 出力

![fi](https://Kasugaccho.github.io/DungeonPicture/Picture/reference/file_sample.png)

# 関連項目

[**dtl::storage::FilePNG**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::storage::FilePNG-(%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::storage::FileJPG**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::storage::FileJPG-(%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::storage::FileBMP**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::storage::FileBMP-(%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::storage::FileTGA**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::storage::FileTGA-(%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::storage::FileHDR**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::storage::FileHDR-(%E3%82%B9%E3%83%88%E3%83%AC%E3%83%BC%E3%82%B8%E3%82%AF%E3%83%A9%E3%82%B9))