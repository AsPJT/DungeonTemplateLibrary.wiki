### バージョン：0.4.11.0以降

[**`<DTL/Retouch/Addition.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Retouch/Addition.hpp)

```cpp
namespace dtl::retouch {
  template <typename T>
  class Addition;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|可能✅|

# 概要

`Addition`とは **"Matrixの描画範囲を指定値で足し算する"** 機能を持つクラスである。

描画範囲の全てを必ず塗りつぶすとは限らない **(Matrixの初期化が必要)** 。

# メンバ関数

### 描画

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**draw**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::draw-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画する|v0.4.11|
|[**drawArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::drawArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画する|v0.4.11|
|[**create**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::create-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画してMatrixを返す|v0.4.11|
|[**createArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画してMatrixを返す|v0.4.11|

### 描画範囲取得/描画値取得

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**getPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを取得|v0.4.11|
|[**getPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを取得|v0.4.11|
|[**getWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを取得|v0.4.11|
|[**getHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを取得|v0.4.11|
|[**getValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を取得|v0.4.11|

### 描画範囲指定/描画値指定

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**setPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを指定|v0.4.11|
|[**setPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを指定|v0.4.11|
|[**setWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを指定|v0.4.11|
|[**setHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを指定|v0.4.11|
|[**setPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標(X,Y)を指定|v0.4.11|
|[**setRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画範囲(X,Y,W,H)を指定|v0.4.11|
|[**setValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を指定|v0.4.11|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**clearPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを消去|v0.4.11|
|[**clearPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを消去|v0.4.11|
|[**clearWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを消去|v0.4.11|
|[**clearHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを消去|v0.4.11|
|[**clearPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標(X,Y)を消去|v0.4.11|
|[**clearRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画範囲(X,Y,W,H)を消去|v0.4.11|
|[**clearValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を消去|v0.4.11|




# 例 (C++11)
```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 5>, 6> matrix{ {} };

	dtl::shape::AscendingOrder<shape_t>(10).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);

	dtl::retouch::Addition<shape_t>(100).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	return 0;
}
```
### 出力
```
10,11,12,13,14,
15,16,17,18,19,
20,21,22,23,24,
25,26,27,28,29,
30,31,32,33,34,
35,36,37,38,39,
110,111,112,113,114,
115,116,117,118,119,
120,121,122,123,124,
125,126,127,128,129,
130,131,132,133,134,
135,136,137,138,139,
```
