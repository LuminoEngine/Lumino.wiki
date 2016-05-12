Windows 上でのビルド
====================

必要条件
--------------------
- Visual Studio 2015
- [Cmake 3.0](https://cmake.org/)

ソースコードを取得する
--------------------
git リポジトリをクローンし、サブモジュールを更新することで依存するモジュールを取得します。

``````````
git clone https://github.com/lriki/Lumino.git
cd Lumino
git submodule update --init
``````````

Visual Studio プロジェクトを作成する
--------------------
cmake を使用して、Visual Studio プロジェクトファイル (.sln と .vcxproj) を作成します。

``````````
mkdir build
cd build
cmake -G "Visual Studio 14 2015" ..
``````````

Visual Studio プロジェクトをビルドする
--------------------
Visual Studio で build/Lumino.sln を開き、[Ctrl+Shift+B] などでビルドを実行します。

ビルド後、ライブラリファイルは lib/Release (or lib/Debug) フォルダに出力されます。
