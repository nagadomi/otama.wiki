[examples/ukbench](https://github.com/nagadomi/otama/tree/master/examples/ukbench) に[Recognition Benchmark Images](http://vis.uky.edu/~stewe/ukbench/)(ukbench)のスコアを算出する例があります。

ukbenchは、特定物体認識のベンチマークデータです。
以下のような各物体を4つの異なる見え方で撮影した写真10200枚(2550物体*4)からなります。

![ukbench](https://raw.githubusercontent.com/nagadomi/misc-image/master/otama/ukbench.png)

ベンチマークでは、各写真をクエリに類似度の高い上位4つの写真を検索し、4つのうちの正解数の平均をスコアとします。最高スコアは4です。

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

## 実験結果
<table>
  <tr><th>Driver</th><th>UKB Score</th></tr>
  <tr><td>bovw2k</td><td>2.88</td></tr>
  <tr><td>bovw8k</td><td>3.01</td></tr>
  <tr><td>sboc (color)<td>3.2</td></tr>
  <tr><td>bovw2k_sboc</td><td>3.59</td></tr>
  <tr><td>bovw8k_sboc (sim)</td><td>3.64</td></tr>                                             
  <tr><td>bovw512k_iv (id)</td><td>3.0</td></tr>
  <tr><td>vlad_nodb</td><td>3.16</td></tr>                                                       
</table>

色を使っているドライバ(color,sim)でスコアが高いのは、物体ごとの撮影環境(背景など)が同じことが影響しています。                                               