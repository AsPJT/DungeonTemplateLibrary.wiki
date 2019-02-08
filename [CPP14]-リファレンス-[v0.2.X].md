# C++14

# 基本用語

## 地形変数(Dungeon Variable)

地形データの変数。
ここでは`dungeon_t`と記載する。

### 使用例

```cpp
using dungeon_t = std::uint_fast8_t;
```

## 地形生成クラス(Dungeon Template Class)

名前の通り地形を生成するクラスである。
例えば`RogueLike`クラスや`Simple Voronoi Island`クラスのことを指す。

### 宣言方法

地形変数をテンプレートに指定して宣言する。

```cpp
dtl::generator::dungeon::stl::RogueLike<dungeon_t> generation;
```

### 宣言&生成

宣言時にコンストラクタで"地形配列"と"各地形生成クラスのパラメータ"を指定する。

```cpp
dtl::generator::dungeon::stl::RogueLike<dungeon_t> generation(matrix, 50);
```

### 生成

create関数で"地形配列"と"各地形生成クラスのパラメータ"を指定する。

```cpp
generation.create(matrix, 50);
```

![rl4](https://github.com/Kasugaccho/DTL_RogueLike/blob/master/picture/rl4.gif)

## 地形配列(Dungeon Matrix)

ダンジョンの地形データを格納する配列。
多くの場合、STLを使用する。

記事ではmatrixという名前で宣言する。

### 使用例(固定長配列)

```cpp
std::array<std::array<dungeon_t, dungeon_size_x>, dungeon_size_y> matrix{ {} };
```

### 使用例(可変長配列)

```cpp
std::vector<std::vector<dungeon_t>> matrix(dungeon_size_y, std::vector<dungeon_t>(dungeon_size_x, 0));
```

## 乱数生成

### 乱数を生成する(32bit)

```cpp
std::uint_fast32_t dtl::random::mersenne_twister_32bit();
```

例
```cpp
#include <iostream>
#include "DTL.hpp"

int main() {

	for (int i{}; i < 10; ++i)
		std::cout << dtl::random::mersenne_twister_32bit() << std::endl;

	return 0;
}
```
出力例
```
875639570
3539211287
688681168
3806140501
157396773
729477269
2014359681
306063025
4211512868
3067440185
```

### 0から(n-1)までの範囲の乱数を生成する(32bit)

```cpp
std::int_fast32_t dtl::random::mersenne_twister_32bit(std::int_fast32_t n);
```

例
```cpp
#include <iostream>
#include "DTL.hpp"

int main() {

	for (int i{}; i < 10; ++i)
		std::cout << dtl::random::mersenne_twister_32bit(6) << std::endl;

	return 0;
}
```
出力例
```
2
3
0
4
1
5
1
5
3
4
```

### startからendまでの範囲の乱数を生成する(32bit)
```cpp
std::int_fast32_t dtl::random::mersenne_twister_32bit(std::int_fast32_t start, std::int_fast32_t end);
```

例
```cpp
#include <iostream>
#include "DTL.hpp"

int main() {

	for (int i{}; i < 10; ++i)
		std::cout << dtl::random::mersenne_twister_32bit(0, 4) << std::endl;

	return 0;
}
```
出力例
```
3
4
2
0
0
1
4
2
4
3
```

### 0.5(50%)の確率でtrueが出る乱数
```cpp
bool dtl::random::mersenne_twister_32bit.probability();
```

例
```cpp
#include <iostream>
#include "DTL.hpp"

int main() {

	for (int i{}; i < 10; ++i)
		std::cout << dtl::random::mersenne_twister_32bit.probability() << std::endl;

	return 0;
}
```
出力例
```
1
0
1
0
0
1
1
1
0
0
```

### nの確率でtrueが出る乱数
```cpp
bool dtl::random::mersenne_twister_32bit.probability(double n);
```

例
```cpp
#include <iostream>
#include "DTL.hpp"

int main() {

	for (int i{}; i < 10; ++i)
		std::cout << dtl::random::mersenne_twister_32bit.probability(0.7) << std::endl;

	return 0;
}
```
出力例
```
1
0
1
1
0
0
1
1
1
1
```

### SEEDの変更(自動)
```cpp
bool dtl::random::mersenne_twister_32bit.seed();
```
### SEEDの変更(手動)
```cpp
bool dtl::random::mersenne_twister_32bit.seed(std::uint_fast32_t seed);
```