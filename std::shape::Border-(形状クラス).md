### バージョン：0.4.X以降

**`<Shape/Border.hpp>`**

```cpp
namespace dtl::shape {
  template <typename T>
  class Border;
}
```

# 概要

`Border`とは **"Matrixの描画範囲の周囲1マスに描画値を設置する"** 機能を持つクラスである。

# メンバ関数

### 描画

|名前|説明|対応バージョン|
|:---|:---|:---|
|draw|Matrixに描画する|v0.4.X|
|create|Matrixに描画してMatrixを返す|v0.4.X|

### 描画範囲取得/描画値取得

|名前|説明|対応バージョン|
|:---|:---|:---|
|getPointX|描画始点座標Xを取得|v0.4.X|
|getPointY|描画始点座標Yを取得|v0.4.X|
|getWidth|描画横幅Wを取得|v0.4.X|
|getHeight|描画縦幅Hを取得|v0.4.X|
|getValue|描画値を取得|v0.4.X|

### 描画範囲指定/描画値指定

|名前|説明|対応バージョン|
|:---|:---|:---|
|setPointX|描画始点座標Xを渡す|v0.4.X|
|setPointY|描画始点座標Yを渡す|v0.4.X|
|setWidth|描画横幅Wを渡す|v0.4.X|
|setHeight|描画縦幅Hを渡す|v0.4.X|
|setPoint|描画始点座標(X,Y)を渡す|v0.4.X|
|setRange|描画範囲(X,Y,W,H)を渡す|v0.4.X|
|setValue|描画値を渡す|v0.4.X|

### 例

|名前|説明|対応バージョン|
|:---|:---|:---|
|||v0.4.X|
|||v0.4.X|



### 