### Select Language 🌐
[**English** 🇬🇧](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect)
[**/ 日本語** 🇯🇵](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

---

### DTL Version 0.4.0.0-

**`<DTL/Shape/Rect.hpp>`**

```cpp
namespace dtl::shape {
  template <typename T>
  class Rect;
}
```

* `T` is 1 bit or more.

# Support

|Name|Support|
|:---|:---|
|[非長方形Matrix](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E9%9D%9E%E9%95%B7%E6%96%B9%E5%BD%A2Matrix)|True✅|

# Overview

`Rect` is a class that sets drawing values in the drawing range of Matrix.

Fill the entire drawing area.

# Member Functions

### drawing

|Name|Description|Minimum Version|
|:---|:---|:---|
|[**draw**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::draw-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Draw on Matrix.|v0.4.0|
|[**drawArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::drawArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Draw on Matrix.|v0.4.0|
|[**drawAdd**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::drawAdd-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Draw on Matrix.|v0.4.12|
|[**create**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::create-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Draw on Matrix.|v0.4.0|
|[**createArray**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::createArray-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Draw on Matrix.|v0.4.0|

### Get drawing range / Get drawing value

|Name|Description|Minimum Version|
|:---|:---|:---|
|[**getPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Gets the drawing start point coordinate X.|v0.4.0|
|[**getPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Gets the drawing start point coordinate Y.|v0.4.0|
|[**getWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Gets the drawing width.|v0.4.0|
|[**getHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Gets the drawing height.|v0.4.0|
|[**getValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::getValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Gets the drawing value.|v0.4.0|

### Set drawing range / Set drawing value

|Name|Description|Minimum Version|
|:---|:---|:---|
|[**setPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing start point coordinate X.|v0.4.0|
|[**setPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing start point coordinate Y.|v0.4.0|
|[**setWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing width.|v0.4.0|
|[**setHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing height.|v0.4.0|
|[**setPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing start point coordinates (X, Y).|v0.4.0|
|[**setRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing range (X, Y, W, H).|v0.4.0|
|[**setValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::setValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Set the drawing value.|v0.4.0|

### Clear drawing range / Clear drawing value

|Name|Description|Minimum Version|
|:---|:---|:---|
|[**clearPointX**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointX-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the drawing start coordinate X to the initial value (deletes the drawing start coordinate X).|v0.4.0|
|[**clearPointY**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPointY-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the drawing start coordinate Y to the initial value (deletes the drawing start coordinate Y).|v0.4.0|
|[**clearWidth**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearWidth-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the width of the range (X axis direction) to the initial value (deletes the drawing width).|v0.4.0|
|[**clearHeight**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearHeight-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the height of the range (Y axis direction) to the initial value (deletes the drawing height).|v0.4.0|
|[**clearPoint**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearPoint-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the drawing start coordinate (X, Y) to the initial value (deletes the drawing start coordinate (X, Y)).|v0.4.0|
|[**clearRange**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearRange-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the drawing range to the initial value (deletes the drawing range (X, Y, W, H)).|v0.4.0|
|[**clearValue**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::XX::YY::clearValue-(%E5%BD%A2%E7%8A%B6%E6%8F%8F%E7%94%BB))|Resets the drawing value to the initial value (deletes the drawing value).|v0.4.0|

# Constructor

```cpp
dtl::shape::Rect<shape_t>(draw_value).draw(matrix, width, height);
```

### draw_value

[![Rect](https://Kasugaccho.github.io/DungeonPicture/Picture/View/Rect.gif)](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::Rect-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

# Example (C++11)
```cpp
#include <DTL.hpp>
#include <cstdint>
#include <array>

int main() {

	using shape_t = std::uint_fast8_t;
	std::array<std::array<shape_t, 16>, 12> matrix{ {} };

	dtl::shape::Rect<shape_t>(1).draw(matrix);

	dtl::console::OutputNumber<shape_t>(",").draw(matrix);
	dtl::console::OutputString<shape_t>("//", "##").draw(matrix);

	return 0;
}
```
### Output
```
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,
################################
################################
################################
################################
################################
################################
################################
################################
################################
################################
################################
################################
```

# Image

![di](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/2D/fixed/dungeon_init.png)

# Related Item

[**dtl::utility::Init**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::utility::Init-(実用クラス))