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
dtl::RogueLike<dungeon_t> rogue_like;
```

### 宣言&生成

宣言時にコンストラクタで"地形配列"と"各地形生成クラスのパラメータ"を指定する。

```cpp
dtl::RogueLike<dungeon_t> rogue_like(dungeon, 50);
```

### 生成

create関数で"地形配列"と"各地形生成クラスのパラメータ"を指定する。

```cpp
rogue_like.create(dungeon, 50);
```

![rl4](https://github.com/Kasugaccho/DTL_RogueLike/blob/master/picture/rl4.gif)

## 地形配列(Dungeon Matrix)

ダンジョンの地形データを格納する配列。
多くの場合、STLを使用する。

記事ではdungeonという名前で宣言する。

### 使用例(固定長配列)

```cpp
std::array<std::array<dungeon_t, dungeon_size_x>, dungeon_size_y> dungeon{ {} };
```

### 使用例(可変長配列)

```cpp
std::vector<std::vector<dungeon_t>> dungeon(dungeon_size_y, std::vector<dungeon_t>(dungeon_size_x, 0));
```

## DungeonBinarization.hpp

地形配列の値を2値化する機能を提供するヘッダー。

ここでは指定する地形配列変数型を`STL_`
地形配列内部の整数型を`Int_`
と定義する。

### value_区分

```cpp
void dungeonBinarization(STL_& stl_, const Int_ value_);
```
```cpp
void dungeonBinarization_RangeBasedFor(STL_& stl_, const Int_ value_);
```

配列内の値がvalue_以上の値の場合は1を代入し、それ以外の場合は0を代入する。
後者は範囲ベースfor版。

```cpp
void dungeonBinarizationBool(STL_& stl_, STL2_& stl2_, const Int_ value_);
```

stl_配列内の値がvalue_以上の値の場合は、stl2_配列に1を代入し、それ以外の場合は0を代入する。

### true区分

```cpp
void dungeonBinarization(STL_& stl_);
```

```cpp
void dungeonBinarization_RangeBasedFor(STL_& stl_);
```

配列内の値がtrueの場合は1を代入し、それ以外の場合は0を代入する。
後者は範囲ベースfor版。

```cpp
void dungeonBinarizationBool(STL_& stl_, STL2_& stl2_);
```

stl_配列内の値がtrueの場合は、stl2_配列に1を代入し、それ以外の場合は0を代入する。

## DungeonNoise.hpp

地形配列の値にノイズを発生させる機能を提供するヘッダー。

ここでは指定する地形配列変数型を`STL_`
地形配列内部の整数型を`Int_`
ノイズ発生確率を`double`の`rbool_`
ノイズ発生の値置換を`Int_`の`true_tile_`と`false_tile_`
と定義する。

### 通常ノイズ(Bool版)

```cpp
void noiseBool(STL_& stl_, const double rbool_, const Int_ true_tile_ = 1, const Int_ false_tile_ = 0);
```


```cpp
void noiseBool_RangeBasedFor(STL_& stl_, const double rbool_, const Int_ true_tile_ = 1, const Int_ false_tile_ = 0);
```

ノイズ発生確率が`true`の時、
配列内の値が`true`の場合は`false_tile_`を代入し、`false`の場合は`true_tile_`を代入する。
後者は範囲ベースfor版。

### 岸ノイズ(Bool版)

```cpp
void noiseShoreBool(STL_& stl_, const double rbool_);
```


```cpp
void rnoiseShoreBool(STL_& stl_, const double rbool_);
```

"ノイズ発生確率が`true`"かつ"隣接するマスの値が異なる(岸)"の時、
配列内の値が`true`の場合は`false`を代入し、`false`の場合は`true`を代入する。

`noiseShoreBool`は上方向からの探査、
`rnoiseShoreBool`は下方向からの探査である。

![roll.gif](https://qiita-image-store.s3.amazonaws.com/0/213065/c96629a3-802b-8d13-b943-1258e8b10c77.gif)

```cpp
void noiseShoreBothBool(STL_& stl_, const double rbool_);
```


```cpp
void noiseShoreBothBool(STL_& stl_, const double rbool1_, const double rbool2_);
```


```cpp
void rnoiseShoreBothBool(STL_& stl_, const double rbool_);
```


```cpp
void rnoiseShoreBothBool(STL_& stl_, const double rbool1_, const double rbool2_);
```

`noiseShoreBool`と`rnoiseShoreBool`の両方の操作を行う。

### 岸ノイズ

```cpp
void noiseShore(STL_& stl_, const double rbool_, const Int_ true_tile_ = 1, const Int_ false_tile_ = 0);
```


```cpp
void rnoiseShore(STL_& stl_, const double rbool_, const Int_ true_tile_ = 1, const Int_ false_tile_ = 0);
```

ノイズ発生確率が`true`かつ"隣接するマスの値が異なる(岸)"の時、
配列内の値が`true`の場合は`false_tile_`を代入し、`false`の場合は`true_tile_`を代入する。

`noiseShoreBool`は上方向からの探査、
`rnoiseShoreBool`は下方向からの探査である。

```cpp
void noiseShoreOver(STL_& stl_, const double rbool_, const Int_ true_tile_ = 1, const Int_ false_tile_ = 0);
```


```cpp
void rnoiseShoreOver(STL_& stl_, const double rbool_, const Int_ true_tile_ = 1, const Int_ false_tile_ = 0);
```

# 当記事のライセンス
[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg "CC0")](http://creativecommons.org/publicdomain/zero/1.0/deed.ja)