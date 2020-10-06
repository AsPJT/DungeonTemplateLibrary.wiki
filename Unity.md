[![Unity](https://raw.githubusercontent.com/Kasugaccho/Kasugaccho/master/Picture/dungeon_template_library_unity.png)](https://github.com/sitRyo/DungeonTemplateLibraryUnity)

---

# [Download](https://github.com/sitRyo/DungeonTemplateLibraryUnity/releases)

### [>> DungeonTemplateLibraryUnity - releases](https://github.com/sitRyo/DungeonTemplateLibraryUnity/releases)

### [>> API reference 📚](https://github.com/sitRyo/DungeonTemplateLibraryUnity/wiki/API-reference)

# Comparison

### C# (DungeonTemplateLibrary for Unity)

```cs
int[,] matrix = new int[height, width];

DTL.Shape.SimpleRogueLike simpleRogueLike = new DTL.Shape.SimpleRogueLike(1, 2, 4, 5, 5, 2, 5, 2);

simpleRogueLike.Draw(matrix);
```

### C++ (DungeonTemplateLibrary)

```cpp
std::array<std::array<int, width>, height> matrix{ {} };

dtl::shape::SimpleRogueLike<int> simpleRogueLike(1, 2, 4, 5, 5, 2, 5, 2);

simpleRogueLike.draw(matrix);
```

### C# / C++

|C#|C++|Name|
|:---|:---|:---|
|matrix[y, x]|matrix[y][x]|array type|
|DTL.Shape.|dtl::shape::|namespace|
|draw(matrix)|Draw(matrix)|function name|

---

# Demo 🎮

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/rl540.gif)](https://github.com/sitRyo/DungeonTemplateLibraryUnity)

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/rl270_ch.gif)](https://github.com/sitRyo/DungeonTemplateLibraryUnity)

---

# Picture 🖼️

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/sc3.png)](https://github.com/sitRyo/DungeonTemplateLibraryUnity)

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/sc2.png)](https://github.com/sitRyo/DungeonTemplateLibraryUnity)

[![Unity](https://github.com/Kasugaccho/DungeonPicture/blob/master/Picture/Unity/Screenshot/sc1.png)](https://github.com/sitRyo/DungeonTemplateLibraryUnity)

---

# Related Item

[**Unreal Engine 4**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/Unreal-Engine-4)