otamaはコンテンツベースの画像検索エンジンを構築するために作られたライブラリです。
画像をクエリに画像を検索する検索エンジンを構築できます。また画像同士の類似度を求めたり、特徴量を得るためのライブラリとしても使用できます。

ドライバというレイヤに様々な画像特徴とその類似尺度での検索エンジンが実装されていて、それらを共通のAPIで扱います。

現在、C言語とRubyのインターフェースがあります。[examples](https://github.com/nagadomi/otama/tree/master/examples)にはRPCサーバーの例があります。

- [[Getting Started]]
- [[Example/Demo Application]]
  - [[example-webapp]]
  - [[example-rpc]]
  - [[example-ukbench]]
- Installation
  - [ソースコードからのビルド](wiki/Building from source)
  - [[Windows Binary]]
  - [古いバージョンからのアップグレード](wiki/Upgrade)
- [[Utility Commands]]
- [[Ruby API]]
- [[C API]]
- Drivers
  - bovw*
    - bovw2k
    - bovw8k
    - bovw512k_iv (id)
    - bovw512k_iv_ldb (id)
    - bovw8k_sboc (sim)
    - bovw*_nodb
  - vlad*
    - vlad_nodb
    - vlad64_nodb
    - vlad128_nodb
    - vlad256_nodb
    - vlad512_nodb
  - sboc (color)
  - lmca*
    - lmca_vlad
    - lmca_hsv
    - lmca_vlad_hsv
    - lmca_vladhsv
    - lmca*_nodb
- Miscellaneous
  - [[Install leveldb]]