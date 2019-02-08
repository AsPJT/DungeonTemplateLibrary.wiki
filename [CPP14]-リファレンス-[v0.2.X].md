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

