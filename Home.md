otamaはコンテンツベースの画像検索エンジンを構築するために作られたライブラリです。
画像をクエリに画像を検索する検索エンジンを構築できます。また画像同士の類似度を求めたり、特徴量を得るためのライブラリとしても使用できます。

ドライバというレイヤに様々な画像特徴とその類似尺度での検索エンジンが実装されていて、それらを共通のAPIで扱います。

現在、C言語とRubyのインターフェースがあります。[examples](https://github.com/nagadomi/otama/tree/master/examples)にはRPCサーバーの例があります。

- [[Getting Started]]
- [[Example/Demo Application]]
- Installation
  - [ソースコードからのビルド](wiki/Building from source)
  - [[Windows Binary]]
- [古いバージョンからのアップグレード](wiki/Upgrade)
- [[Ruby API Reference]]
- [[C API Reference]]
- [[Driver Reference]]
- [[Tips]]
- misc
  - [[Install leveldb]]