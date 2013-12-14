[examples/ukbench](https://github.com/nagadomi/otama/tree/master/examples/ukbench) にUKBのスコアを算出する例があります。

[Recognition Benchmark Images](http://vis.uky.edu/~stewe/ukbench/)を実行します。

## ukbenchデータを配置

データファイルは2GB以上あります。
 
    wget http://www.vis.uky.edu/~stewe/ukbench/ukbench.zip
    unzip -d ukbench ukbench.zip
 
./filelist.txtにあらかじめ作っておいた画像のパス一覧があります。
ファイル名やパスが変わっている場合は

    find ./ukbench/full/ -name "*.jpg" > filelist.txt

などと作り直してください。

## 設定を編集

`config.yaml`がotamaの設定ファイルなので必要なら編集します。
編集しない場合`sim`ドライバで動きます。

`id`ドライバを使う場合は `hit_threshold` を`1`に設定しないとスコアが落ちます。

## 画像をインポート

    ./import.sh

終わるまで待ちます。マシンの性能とDBDによりますが3分～30分くらいだと思います。
import.shでやっていることについては、[[example-webapp]]を参照してください。

## ベンチマーク

ベンチマークを実行します。

    ruby ukbench.rb

数十秒で結果が出ると思います。

## vlad_nodbのベンチマーク

`vlad_nodb`は検索機能がないので、`otama_similarity`だけを使って無理やりベンチマークする処理を書いています。効率的なコードではないのでかなり計算時間がかかります。

    g++ ukbench_vlad.cpp  -Wall -fopenmp -D_GLIBCXX_PARALLEL -O2 -o ukbench_vlad -lotama

でコンパイルすると、`ukbench_vlad`という実行形式ができるので、

    ./ukbench_vlad

で実行します。
