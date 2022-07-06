文字列 (ln::String)
==========

文字列を扱うときは `ln::String` クラスを使います。 `ln::String` は UTF-32 (char32_t) で文字列を保持します。UTF-32 の文字や文字列リテラルには、`U'A'`, `U"ABC"` のように U プレフィックスを付けます。

```cpp
ln::String s = U"Hello!";
std::cout << s;
```

文字列を連結する
----------

`+=` や `+` 演算子を使うのが簡単です。

```cpp
ln::String str = U"Hello";
str += U", ";
str = str + U"world!";

std::cout << str; // => "Hello, world!"
```

長い文字列を連結する場合、上記のような演算子よりも concat を使用すると高速に連結できます。

```cpp
ln::String str = ln::String::concat(U"LongString1", U"-", U"LongString2");

std::cout << str; // => "LongString1-LongString2"
```

文字列が空かどうかを確認する
----------

```cpp
ln::String str = U"ABC";

if (str.isEmpty()) {
    // 空である
}
```

```cpp
ln::String str = U"ABC";

if (str) {
    // 空ではない
}

if (!str) {
    // 空である
}
```

書式指定文字列
----------

`ln::format()` を使うことで、書式指定文字列を使用した文字列の整形ができます。

```cpp
ln::format(U"Hello, {}!", U"World");  // => "Hello, World!"
ln::format(U"{:08d}.txt", 12345);     // => "00012345.txt"
ln::format(U"0x{:x}", 255);           // => "0xff"
ln::format(U"0x{:04X}", 255);         // => "0x00FF"
```

書式文字列の構文は [fmt](https://fmt.dev/latest/syntax.html) ライブラリと同様です。

文字列の一部を取り出す {#a-substr}
----------

```
ln::String s1 = U"abcdef";
ln::String s2 = s.substr(2, 3);      // => "cde";
```



