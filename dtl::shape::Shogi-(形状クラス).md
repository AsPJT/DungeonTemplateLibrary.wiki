### バージョン：0.4.10.0以降

[**`<DTL/Shape/Shogi.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/Shogi.hpp)

```cpp
namespace dtl::shape {
  template <typename T>
  class Shogi;
}
```

※ **`T`** は1bit以上の型

# 概要

`Shogi`とは **"Matrixの描画範囲に将棋の駒を初期位置に設置する"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶすとは限らない **(Matrixの初期化が必要)** 。

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|可能✅|

# 例 (C++11)

```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 9>, 9> matrix{ {} };

	dtl::shape::Shogi<shape_t>(
		1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14,
		15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28).draw(matrix);

	dtl::console::OutputString<shape_t>(
		" *   ", "fuh< ", "fuh> ", "tok< ", "tok> ", "kyo< ", "kyo> ", "nky< ", "nky> ", "kei< ", "kei> ", "nke< ", "nke> ", "gin< ", "gin> ",
		"ngi< ", "ngi> ", "his< ", "his> ", "ryo< ", "ryo> ", "kak< ", "kak> ", "rym< ", "rym> ", "kin< ", "kin> ", "osh< ", "gyo> ").draw(matrix);

	return 0;
}
```
### 出力
```
kyo< kei< gin< kin< osh< kin< gin< kei< kyo<
 *   his<  *    *    *    *    *   kak<  *
fuh< fuh< fuh< fuh< fuh< fuh< fuh< fuh< fuh<
 *    *    *    *    *    *    *    *    *
 *    *    *    *    *    *    *    *    *
 *    *    *    *    *    *    *    *    *
fuh> fuh> fuh> fuh> fuh> fuh> fuh> fuh> fuh>
 *   kak>  *    *    *    *    *   his>  *
kyo> kei> gin> kin> gyo> kin> gin> kei> kyo>
```

# 関連項目

[**dtl::shape::Chess**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Chess-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::shape::Reversi**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Reversi-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))