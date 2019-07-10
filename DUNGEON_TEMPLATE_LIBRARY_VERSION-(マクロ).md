### バージョン：0.4.6.0以降

**`<DTL/DTL.hpp>`** (v0.4.6-0.4.10)

**`<DTL/Version/Version.hpp>`** (v0.4.11-)

```cpp
#ifndef DUNGEON_TEMPLATE_LIBRARY_VERSION
#define DUNGEON_TEMPLATE_LIBRARY_VERSION (NUMBER)
#endif
```

※ **`NUMBER`** は20170731以上の数値(long型)

# 概要

`DUNGEON_TEMPLATE_LIBRARY_VERSION`とは **"DungeonTemplateLibraryのバージョン(更新日付)が書かれている"** マクロである。

`更新された年 * 10000 + 更新された月 * 100 + 更新された日` の値となる。