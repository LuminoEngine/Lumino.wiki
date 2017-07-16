Windows 上でのビルド
====================

必要条件
--------------------
- Visual Studio 2017
- [Cmake 3.0+](https://cmake.org/)
- Python 3.0+


ビルド手順
--------------------
build.py を使い、各タスクを実行します。

```
python build.py [task]
```

| task          | 説明 |
|---------------|-----|
| (None)        | デフォルトのタスク (MakeInstaller) を実行します  |
| MakeProjects  | Lumino をビルドするためのプロジェクト (Visual Studio のソリューションファイルなど) を Build フォルダに作成します。 |
| MakeInstaller | Lumino をビルドし、インストーラを作成します。 |

### MakeProjects
Lumino の開発を行う場合に使用します。

ファイルは `Package/Release/Lumino` 以下に出力されます。
例えば、Visual Studio 2017 向けのパッケージは `Package/Release/Lumino/MSVC2017` です。

このまま Lumino を使用する場合、インクルードパスとライブラリパスは以下のパスを参照してください。
- `Package/Release/Lumino/MSVC2017/Include`
- `Package/Release/Lumino/MSVC2017/Lib`

### MakeInstaller
ファイルは `Package/Release/Lumino` 以下に出力されます。


