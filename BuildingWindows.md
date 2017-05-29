Windows 上でのビルド
====================

必要条件
--------------------
- Visual Studio 2017
- [Cmake 3.0+](https://cmake.org/)


ビルド手順
--------------------

### タスクランナーを起動する
Lumino は複雑なビルド手順を自動化するためのタスクランナーを用意しています。
(付け焼刃感がものすごいのでもっといいツールがあったら変えるかも・・・)

Visual Studio で LuminoBuild.sln を開き [Ctrl+F5] などでプログラムを起動します。

![](img/2017-05-29_19h12_18.png)



### 依存ファイルを準備する
コマンド `setup` を入力します。

ビルドに必要なツールやライブラリがダウンロードされます。


### C++ ライブラリをビルドする
コマンド `cpp-b` を入力します。


### C++ 配布用パッケージを作る
コマンド `cpp-p` を入力します。

ファイルは `Package/Release/Lumino` 以下に出力されます。
例えば、Visual Studio 2017 向けのパッケージは `Package/Release/Lumino/MSVC2017` です。

このまま Lumino を使用する場合、インクルードパスとライブラリパスは以下のパスを参照してください。
- `Package/Release/Lumino/MSVC2017/Include`
- `Package/Release/Lumino/MSVC2017/Lib`


### インストーラを作る
コマンド `installer` を入力します。

ファイルは `Package/Release/Lumino` 以下に出力されます。


