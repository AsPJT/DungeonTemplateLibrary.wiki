### バージョン：0.4.0.0以降

[**`<DTL/Shape/PointGridAndSomeBlocksWithBorder.hpp>`**](https://github.com/Kasugaccho/DungeonTemplateLibrary/blob/master/include/DTL/Shape/PointGridAndSomeBlocksWithBorder.hpp)

```cpp
namespace dtl::shape {
  template <typename T>
  class PointGridAndSomeBlocksWithBorder;
}
```

※ **`T`** は1bit以上の型

# 対応機能

|機能名|対応|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|可能✅|

# メンバ関数

### 描画

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**draw**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::draw-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画する|v0.4.X|
|[**drawArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::drawArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画する|v0.4.X|
|[**create**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::create-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画してMatrixを返す|v0.4.X|
|[**createArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Matrixに描画してMatrixを返す|v0.4.X|

### 描画範囲取得/描画値取得

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**getPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを取得|v0.4.X|
|[**getPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを取得|v0.4.X|
|[**getWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを取得|v0.4.X|
|[**getHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを取得|v0.4.X|
|[**getValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を取得|v0.4.X|

### 描画範囲指定/描画値指定

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**setPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを指定|v0.4.X|
|[**setPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを指定|v0.4.X|
|[**setWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを指定|v0.4.X|
|[**setHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを指定|v0.4.X|
|[**setPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標(X,Y)を指定|v0.4.X|
|[**setRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画範囲(X,Y,W,H)を指定|v0.4.X|
|[**setValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を指定|v0.4.X|

### 描画範囲消去/描画値消去

|名前|説明|対応バージョン|
|:---|:---|:---|
|[**clearPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Xを消去|v0.4.X|
|[**clearPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標Yを消去|v0.4.X|
|[**clearWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画横幅Wを消去|v0.4.X|
|[**clearHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画縦幅Hを消去|v0.4.X|
|[**clearPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画始点座標(X,Y)を消去|v0.4.X|
|[**clearRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画範囲(X,Y,W,H)を消去|v0.4.X|
|[**clearValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|描画値を消去|v0.4.X|



# 例 (C++11)
```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 16>, 12> matrix{ {} };

	dtl::shape::PointGridAndSomeBlocksWithBorder<shape_t>(1, 2, 3).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputString<shape_t>("//", "##", "%%", "==").draw(matrix);

	return 0;
}
```
### 出力
```
2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,
2,0,3,3,3,0,3,3,0,3,0,3,3,3,2,2,
2,3,1,0,1,0,1,0,1,3,1,3,1,0,2,2,
2,0,0,0,3,0,0,3,0,0,3,0,0,3,2,2,
2,0,1,0,1,0,1,3,1,3,1,3,1,3,2,2,
2,0,3,3,0,0,0,3,0,3,3,3,0,3,2,2,
2,0,1,0,1,0,1,0,1,0,1,3,1,3,2,2,
2,3,0,3,3,3,3,3,3,3,0,0,0,3,2,2,
2,0,1,0,1,3,1,3,1,0,1,3,1,0,2,2,
2,0,3,3,0,3,0,0,0,3,0,0,0,0,2,2,
2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,
2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%//======//====//==//======%%%%
%%==##//##//##//##==##==##//%%%%
%%//////==////==////==////==%%%%
%%//##//##//##==##==##==##==%%%%
%%//====//////==//======//==%%%%
%%//##//##//##//##//##==##==%%%%
%%==//==============//////==%%%%
%%//##//##==##==##//##==##//%%%%
%%//====//==//////==////////%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
```

# 画像

![pgfpb](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/2D/random/point_grid_field_put_block.gif)

# 関連項目

[**dtl::shape::PointGrid**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGrid-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::shape::PointGridWithBorder**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PointGridWithBorder-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::shape::Border**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Border-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

[**dtl::shape::BorderOdd**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::BorderOdd-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))