### バージョン：0.4.12.0以降

[**`<DTL/Shape/AscendingOrder2.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/AscendingOrder2.hpp)

```cpp
namespace dtl::shape {
  template <typename T>
  class AscendingOrder2;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|可能✅|

# 概要

`AscendingOrder2`とは **"Matrixの描画範囲に描画値を設置する"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶす。

# メンバ関数

### 描画

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**draw**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::draw-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画する|v0.4.12|
|[**drawArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::drawArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画する|v0.4.12|
|[**create**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::create-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画してMatrixを返す|v0.4.12|
|[**createArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画してMatrixを返す|v0.4.12|

### 描画範囲取得/描画値取得

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**getPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを取得|v0.4.12|
|[**getPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを取得|v0.4.12|
|[**getWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを取得|v0.4.12|
|[**getHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを取得|v0.4.12|
|[**getValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を取得|v0.4.12|

### 描画範囲指定/描画値指定

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**setPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを指定|v0.4.12|
|[**setPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを指定|v0.4.12|
|[**setWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを指定|v0.4.12|
|[**setHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを指定|v0.4.12|
|[**setPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標(X,Y)を指定|v0.4.12|
|[**setRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画範囲(X,Y,W,H)を指定|v0.4.12|
|[**setValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を指定|v0.4.12|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**clearPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを消去|v0.4.12|
|[**clearPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを消去|v0.4.12|
|[**clearWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを消去|v0.4.12|
|[**clearHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを消去|v0.4.12|
|[**clearPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標(X,Y)を消去|v0.4.12|
|[**clearRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画範囲(X,Y,W,H)を消去|v0.4.12|
|[**clearValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を消去|v0.4.12|




# コンストラクタ

**継承元:** [**`<DTL/Range/RectBaseWithValue.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Range/RectBaseWithValue.hpp)

```cpp
dtl::shape::AscendingOrder2<shape_t>(start_value).draw(matrix, width, height);
```

### start_value

[![AscendingOrder2](https://Kasugaccho.github.io/DungeonPicture/Picture/View/AscendingOrder2.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::AscendingOrder2-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

# 例 (C++11)
```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 8>, 12> matrix{ {} };

	dtl::shape::AscendingOrder2<shape_t>(1).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputStringBool<shape_t>("//", "##").draw(matrix);

	return 0;
}
```
### 出力
```
1,13,25,37,49,61,73,85,
2,14,26,38,50,62,74,86,
3,15,27,39,51,63,75,87,
4,16,28,40,52,64,76,88,
5,17,29,41,53,65,77,89,
6,18,30,42,54,66,78,90,
7,19,31,43,55,67,79,91,
8,20,32,44,56,68,80,92,
9,21,33,45,57,69,81,93,
10,22,34,46,58,70,82,94,
11,23,35,47,59,71,83,95,
12,24,36,48,60,72,84,96,
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
////////////////
```

### 参考画像

![ao](https://Kasugaccho.github.io/DungeonPicture/Picture/Normal/ao2.png)