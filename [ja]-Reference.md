# リファレンス
# C++14

ここでは指定する二次元配列変数型をSTL_
二次元配列内部の整数型をInt_
と定義する。

```cpp
void dungeonBinarization(STL_& stl_, const Int_ value_);
```
```cpp
void dungeonBinarization_RangeBasedFor(STL_& stl_, const Int_ value_);
```

配列内の値がvalue_以上の値の場合は1を代入し、それ以外の場合は0を代入する。
後者は範囲ベースfor版。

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

```cpp
void dungeonBinarizationBool(STL_& stl_, STL2_& stl2_, const Int_ value_);
```

stl_配列内の値がvalue_以上の値の場合は、stl2_配列に1を代入し、それ以外の場合は0を代入する。