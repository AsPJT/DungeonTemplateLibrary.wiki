# 前準備

### [1. DTLをダウンロード](https://github.com/Kasugaccho/DungeonTemplateLibrary/releases)

[**>> Releases**](https://github.com/Kasugaccho/DungeonTemplateLibrary/releases)

ダウンロードしたファイルを解凍する。

---

### 2. (プロジェクト名)Build.csに追加記述

C++プロジェクトとしてUE4プロジェクトの `Source/` 以下に `library/DTL` フォルダを作成する。
そこに、DTLライブラリの `include` 以下をコピーする。

UE4プロジェクトを開き直し、 (プロジェクト名)Build.cs に以下を記述。

```cs
PublicIncludePaths.Add(ModuleDirectory + "/library/DTL/");

PrivateDependencyModuleNames.AddRange(new string[] { "Landscape", "LandscapeEditor" });
```