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