ファイルパス (ln::Path)
==========

`ln::Path` クラスは、フォルダ名の連結や絶対パスの判別など、ファイルシステムのパスに特化した文字列クラスです。

ファイルパスの連結
----------

```cpp
ln::Path p1 = U"dir1";

// コンストラクタに2つの文字列を指定する
ln::Path p2(p1, U"dir2");        // => "dir1/dir2"

// std::filesystem::path 同様、/ 演算子で連結できる
ln::Path p3 = p2 / U"dir3";      // => "dir1/dir2/dir3"

// append() で追加ができる
p3.append("file");               // => "dir1/dir2/dir3/file"

// たくさんの文字列を連結する場合、combine() を使うと高速に連結できる
ln::Path p4 = ln::Path::combine(U"dir1", U"dir2", U"file.txt"); // => "dir1/dir2/file"
```


