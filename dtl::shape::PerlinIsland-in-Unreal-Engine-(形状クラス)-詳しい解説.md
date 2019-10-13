# クラスの概要

[**>> dtl::shape::PerlinIsland (形状クラス)**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/dtl::shape::PerlinIsland-(%E5%BD%A2%E7%8A%B6%E3%82%AF%E3%83%A9%E3%82%B9))

# 導入方法

### [0. 前準備を行う](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E3%82%AF%E3%83%A9%E3%82%B9-in-Unreal-Engine)

[**>> クラス in Unreal Engine**](https://github.com/Kasugaccho/DungeonTemplateLibrary/wiki/%E3%82%AF%E3%83%A9%E3%82%B9-in-Unreal-Engine)

上記のリンクに飛び、DTLのダウンロードから(プロジェクト名)Build.csの追加記述を行う。

---

### 1. BlueprintFunctionLibraryを継承したC++クラスを作成

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/36.png)

**`コンテンツブラウザ`** の空白部分を右クリックし、 **`新規C++クラス`** を選択する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/37.png)

**`親クラスを選択`** という画面が出てくるので、 **`BlueprintFunctionLibrary`** を選択する。
そして、 **`次へ`** を選択する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/38.png)

今回は **BlueprintFunctionLibraryを継承したC++クラスを作成** する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/39.png)

この解説では **`PerlinIsland`** という名前を付ける。
そして、 **`クラスを作成`** を選択する。

 **`PerlinIsland.h`** と **`PerlinIsland.cpp`** が生成される。

しばらく待つ。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/40.png)

※別の名前を付けた場合は、 **`(付けた名前).h`** と **`(付けた名前).cpp`** が生成される。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/41.png)

生成された **`PerlinIsland.h`** 。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/42.png)

生成された **`PerlinIsland.cpp`** 。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/43.png)

 **`PerlinIsland.h`** を以下のように変更する。

**PerlinIsland.h**
```cpp
#pragma once

#include "CoreMinimal.h"
#include "Kismet/BlueprintFunctionLibrary.h"
#include "PerlinIsland.generated.h"

UCLASS()
class (プロジェクト名マクロ)_API UPerlinIsland : public UBlueprintFunctionLibrary
{
	GENERATED_BODY()

		UFUNCTION(BlueprintCallable, Category = DTL, meta = (HidePin = "worldContextObject_", DefaultToSelf = "worldContextObject_"))
		static bool perlinIsland(const UObject* worldContextObject_, float frequency, int32 octaves, int32 max_value, int32 min_value);
};
```

※ `(プロジェクト名マクロ)_API` の部分は適宜変更する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/44.png)

 **`PerlinIsland.cpp`** を以下のように変更する。

**PerlinIsland.cpp**
```cpp
#include "PerlinIsland.h"

#include "EngineUtils.h"
#include "Landscape.h"
#include "LandscapeInfo.h"
#include "LandscapeEditor/Public/LandscapeEditorUtils.h"

#include <DTL.hpp>

bool UPerlinIsland::perlinIsland(const UObject* worldContextObject_, float frequency, int32 octaves, int32 max_value, int32 min_value) {

	dtl::shape::PerlinIsland<uint16> generator(
		static_cast<double>(frequency),
		static_cast<size_t>(octaves),
		static_cast<uint16>(max_value),
		static_cast<uint16>(min_value));

	::UWorld* world{ worldContextObject_->GetWorld() };
	for (TActorIterator<ALandscape> actorItr(world); actorItr; ++actorItr) {
		::ALandscape* landscape{ *actorItr };
		if (landscape == nullptr) continue;
		::ULandscapeInfo::RecreateLandscapeInfo(world, false);

		::FIntRect rect{ landscape->GetBoundingRect() };
		const int32 w{ rect.Width() + 1 };
		const int32 h{ rect.Height() + 1 };

		::TArray<uint16> Data;
		Data.Init(0, w * h);
		generator.draw(Data, w, h);
		LandscapeEditorUtils::SetHeightmapData(landscape, Data);
		return true;
	}
	return false;
}
```

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/45.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/46.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/47.png)

---

### 2.Actorを継承したブループリントクラスを作成


![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/48.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/49.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/50.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/51.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/52.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/53.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/54.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/55.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/56.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/57.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/58.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/59.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/60.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/61.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/62.png)

4つの変数を定義する。

|変数名|型|デフォルト値|
|:---|:---|:---|
|frequency|Float|2.0|
|octaves|Integer|10|
|max value|Integer|20000|
|min value|Integer|0|

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/63.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/64.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/65.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/66.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/67.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/68.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/69.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/70.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/71.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/72.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/73.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/74.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/75.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/76.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/77.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/78.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/79.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/80.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/81.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/82.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/83.png)


---

### 3. 完成

 `Landscape` を作成する。
その後に作成したActorをテキトーにレベルに配置する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/84.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/85.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/86.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/87.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/88.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/89.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/90.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/91.png)

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/92.png)