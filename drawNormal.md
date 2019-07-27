```cpp
drawNormal(Matrix_ && matrix_, Args_ && ... args_);
```

# 開始X座標の取得

```cpp
this->start_x
```

# 開始Y座標の取得

```cpp
this->start_y
```

# 終了X座標の取得

```cpp
this->calcEndX(matrix_.getX())
```

```cpp
this->calcEndX(matrix_.getX(row))
```

# 終了Y座標の取得

```cpp
this->calcEndY(matrix_.getY())
```

# 値の設置

```cpp
matrix_.set(col, row, this->draw_value, args_...)
```