Contributing Guidelines
====================

コーディングガイドライン
--------------------
Lumino は明確なコーディング規約を持っていません。
基本的には Google C++ スタイルガイド が示すように、周囲のコードのスタイルに合わせてください。
> コードを書いているところであれば、数分かけてまわりのコードを調べてスタイルを決めましょう。
> もし if 節のまわりに空白があれば、あなたもそうすべきです。
> もしコメントがスターで囲まれた小さなボックス状になっていれば、あなたのコメントもそうしましょう。

必要に応じて以下のように広く使われているガイドラインを参考にしてください。
- [Google C++ スタイルガイド](http://www.textdrop.net/google-styleguide-ja/cppguide.xml)
- [LLVM コーディング基準](http://llvm.org/docs/CodingStandards.html)
- [Qt - API Design Principles](https://wiki.qt.io/API_Design_Principles)
- [POCO C++ Coding Style Guide - Applied Informatics](http://www.appinf.com/download/CppCodingStyleGuide.pdf)


### エラーハンドリング
通常は C++ の例外を使用してエラーを報告します。

戻り値でエラーを報告するのは、処理速度が重要な処理か、例外をサポートしない(C言語で組まれた)外部ライブラリとのインターフェイスなどです。

例外の基本方針は「関数が仕様を満たせなければ全て例外」です。

例外を throw するときは、ln::Exception から派生するクラスを、LN_THROW マクロで throw してください。

また、処理の前提条件を確認するためのアサーションは積極的に使用してください。
その際　assert マクロではなく次のようなマクロを使用すると、前提条件のドキュメント化や報告レベルの制御に役立ちます。

- LN_CHECK_ARG() - 引数の前提条件を確認します。
- LN_CHECK_STATE() - オブジェクトの状態(メンバ変数など)の前提条件を確認します。

```{cpp}
void Sprite::Draw(RenderingContext* context)
{
	LN_CHECK_ARG(context != nullptr);
	LN_CHECK_STATE(m_points != nullptr);
	context->DrawSquare(m_points[0], m_points[1], ...);
	...
```

### ユニットテスト
