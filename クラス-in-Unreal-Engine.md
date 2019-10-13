# 前準備

解説記事の実行環境

|ソフト名|バージョン|
|:---|:---|
|Unreal Engine|4.22.3|
|Visual Studio|2017|
|DTL|0.4.11|

`Unreal Engine` と `Visual Studio` は事前に導入していることを前提に進めます。

---

## [1. DTLをダウンロード](https://github.com/Kasugaccho/DungeonTemplateLibrary/releases)

### [**>> Releases**](https://github.com/Kasugaccho/DungeonTemplateLibrary/releases)

上記のリンクからダウンロードする。
※ なるべく最新のバージョンをダウンロードする。

[![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/1.png)](https://github.com/Kasugaccho/DungeonTemplateLibrary/releases)

ダウンロードされたファイル。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/2.png)

ダウンロードしたファイルを `解凍(すべて展開)` する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/3.png)

名前はお好みで。
展開する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/4.png)

展開後のファイル。中にあるフォルダを開く。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/5.png)

`include` フォルダを開く。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/6.png)

`DTL` フォルダと `DTL.hpp` があることを確認する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/7.png)

---

### 2. UE4のプロジェクトを作成

Epic Games Launcherを起動し、Unreal Engineを起動する。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/8.png)

ライブラリメニューから開く場合。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/9.png)

起動中。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/10.png)

`新規プロジェクト` を選択。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/11.png)

`C++` を選択。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/12.png)

今回は `サードパーソン` を選択。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/13.png)

今回、プロジェクト名は `DTL_Sample` にします。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/14.png)

`プロジェクトを作成` を選択。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/15.png)

Visual Studioが立ち上がります。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/16.png)

UE4が立ち上がりました。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/17.png)

---

## 3. (プロジェクト名)Build.csに追加記述

ここからDTLのヘッダーファイルを取り込むために `(プロジェクト名)Build.cs` を変更していきます。
先ほど開いたVisual Studioを開きます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/18.png)

`ソリューションエクスプローラー` から `Source` を選択します。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/19.png)

中のフォルダが出てくるので、 `(プロジェクト名)` フォルダ(説明ではDTL_Sampleフォルダ)の中の `(プロジェクト名).Build.cs` ファイル(説明ではDTL_Sample.Build.cs)を開きます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/20.png)

`(プロジェクト名).Build.cs` ファイルを開けました。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/21.png)

ソリューションエクスプローラー上部の、 `ソリューション'(プロジェクト名)'` を右クリックします。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/22.png)

メニューが出てくるので `エクスプローラーでフォルダーを開く` を選択します。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/23.png)

開いたフォルダにある `Source` フォルダを開きます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/24.png)

Sourceフォルダにある `(プロジェクト名)` フォルダを開きます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/25.png)

ここに新しいフォルダを作っていきます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/26.png)

右クリックで新規作成を選択し、フォルダーを選択します。新しいフォルダが作成されます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/27.png)

新しく作ったフォルダの名前は `Library` にします。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/28.png)

Libraryフォルダを開きます。右クリックで新規作成を選択し、フォルダーを選択します。新しいフォルダが作成されます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/29.png)

新しく作ったフォルダの名前は `DTL` にします。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/30.png)

`DTL` フォルダに先ほどダウンロードしたDTLのヘッダーファイルを移動していきます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/31.png)

`include` フォルダにある全フォルダと全ファイルを `DTL` フォルダへ移動します。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/32.png)

移動が出来ました。

簡単にまとめると、C++プロジェクトとしてUE4プロジェクトの `Source/` 以下に `library/DTL` フォルダを作成します。
そこに、DTLライブラリの `include` 以下をコピーします。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/33.png)

Visual Studioを開き直します。 `(プロジェクト名).Build.cs` を開きます。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/34.png)

`(プロジェクト名).Build.cs` は以下のように変更します。

![BP](https://kasugaccho.github.io/DungeonPicture/Picture/UE4/PerlinIsland/Number/35.png)

`(プロジェクト名).Build.cs` に追加する記述は以下の通りです。

```cs
PublicIncludePaths.Add(ModuleDirectory + "/Library/DTL/");

PrivateDependencyModuleNames.AddRange(new string[] { "Landscape", "LandscapeEditor" });
```

---

### Before

```cs
using UnrealBuildTool;

public class DTL_Sample : ModuleRules
{
	public DTL_Sample(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay" });
	}
}

```

### After

```cs
using UnrealBuildTool;

public class DTL_Sample : ModuleRules
{
	public DTL_Sample(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicIncludePaths.Add(ModuleDirectory + "/Library/DTL/");

        PrivateDependencyModuleNames.AddRange(new string[] { "Landscape", "LandscapeEditor" });

        PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "HeadMountedDisplay" });
	}
}

```

前準備は以上です。
