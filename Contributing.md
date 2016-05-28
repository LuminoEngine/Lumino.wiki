開発ガイドライン (Contributing Guidelines)
====================

コーディングガイドライン
--------------------
Lumino はプログラムコードを書く上での明確なコーディング規約を持っていません。
基本的には Google C++ スタイルガイド が示すように、周囲のコードのスタイルに合わせてください。
> コードを書いているところであれば、数分かけてまわりのコードを調べてスタイルを決めましょう。
> もし if 節のまわりに空白があれば、あなたもそうすべきです。
> もしコメントがスターで囲まれた小さなボックス状になっていれば、あなたのコメントもそうしましょう。

必要に応じて以下のように広く使われているガイドラインを参考にしてください。
- [Google C++ スタイルガイド](http://www.textdrop.net/google-styleguide-ja/cppguide.xml)
- [LLVM コーディング基準](http://llvm.org/docs/CodingStandards.html)
- [Qt - API Design Principles](https://wiki.qt.io/API_Design_Principles)
- [POCO C++ Coding Style Guide - Applied Informatics](http://www.appinf.com/download/CppCodingStyleGuide.pdf)

ただし、以下のようにプロジェクトの管理上、いくつか留意しなければならないことがあります。

### コメント
公開するクラスや API には Doxygen に対応したコメントを付けてください。

### ソースファイルの文字コード
コメントなどに日本語が含まれる場合は必ず BOM 付き UTF-8 としてください。
Shift_JIS としていると、GCC　などのコンパイラで 5C 問題の原因となります。
