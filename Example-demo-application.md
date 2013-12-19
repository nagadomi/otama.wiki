# デモ/例

## 表紙検索
http://hyoushi.me/

![hyoushi-3](https://raw.github.com/nagadomi/misc-image/master/otama/hyoushi-3.png)
..
![hyoushi-5](https://raw.github.com/nagadomi/misc-image/master/otama/hyoushi-5.png)

`id`ドライバを使ったデモサイトです。`id`ドライバは特定物体認識エンジンを構築するドライバです。

本の表紙をカメラで撮影してアップロードすると撮影した本のデータが出てきてAmazonのレビューが読めます。
1990年〜2012年9月の間に発売された約110万件の書籍の中から検索します。（現在クローラーを止めているため最近の本は検索できません）

メモリ2GBのVPS 1台という非常に小規模な構成で動いていますが、1〜2秒程度で結果が表示できています。(このうち大半はAmazon APIのレスポンスにかかっている時間です)

## AnimeFace Search

http://animeface3.libotama.so/

![animeface-1](https://raw.github.com/nagadomi/misc-image/master/otama/animeface-1.png)

`lmca_vlad_hsv`ドライバを使ったデモサイトです。`lmca_vlad_hsv`ドライバは、ラベル付きデータから画像間の距離関数を学習して、その距離関数に基づいた類似画像検索エンジンを構築するドライバです。

表示される顔をクリックすると似てる顔画像が検索されます。

[animeface-character-dataset](http://www.nurs.or.jp/~nagadomi/animeface-character-dataset/)を学習データにして、それは関係のない大量のイラスト画像から[Imager::AnimeFace](http://anime.udp.jp/imager-animeface.html)を使って切り取った顔をデータベースに登録しています。

## 102 Flowers
http://flowers.libotama.so/

![102flowers](https://raw.github.com/nagadomi/misc-image/master/otama/flowers-1.png) 

AnimeFace Searchと同じことを [102 Category Flower Dataset](http://www.robots.ox.ac.uk/~vgg/data/flowers/102/)のデータセットを使って行ったものです。

前処理を全くしていないので、あまり精度は良くないです。

## otama付属のexamples

[[example webapp]] はSinatraで作ったウェブアプリケーションのサンプルプログラムです。AnimeFace Searchと102 Flowersはこのサンプルプログラムを少し改造しただけのものです。

[[example UKBENCH]] は、otamaで[Recognition Benchmark Images](http://vis.uky.edu/~stewe/ukbench/)のスコアを計算するサンプルプログラムです。

[[example RPC]] は、RPCサーバーのサンプルプログラムです。
