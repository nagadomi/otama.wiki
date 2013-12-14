[examples/example-webapp](https://github.com/nagadomi/otama/tree/master/examples/example-webapp) にウェブアプリケーションのサンプルがあります。
ウェブ上から検索と登録ができます。

http://flowers.libotama.so/ が実際に動いている例です。(登録とアップロード検索はできない設定になっています)

## 必要なライブラリをインストール

必要なパッケージをインストールします。

(Ubuntu/Debian)

    $ sudo apt-get install libmagickcore-dev libmagickwand-dev libmagic-dev

(CentOS)

    $ sudo yum install -y  ImageMagick-devel file-devel

(FreeBSD)

    $ sudo pkg_add -r ImageMagick

Rubyの依存ライブラリをインストールします。

    $ sudo gem install bundler
    $ sudo bundle install

## 設定を編集

`config.yaml`にotamaの設定があるので使用するドライバ等を設定します。

`example-webapp.yaml`にアプリケーションの設定があるので編集します。

## 画像をインポートする

あらかじめ用意した画像ファイルをデータベースにインポートします。

    find path/to/image-dir/ \( -name \*.jpg -o -name \*.png -o -name \*.jpeg \) -print > filelist.txt

と画像ファイルの一覧を作って、

    nohup ./import.sh &

でインポートが開始されます。
(終わるまで待つ)

import.shの中身は、以下のようになっています。

```shell
#!/bin/sh

if [ $# -ne 1 ]; then
    filename="./filelist.txt"
else
    filename=$1
fi
renice 19 -p $$
otama_create_database -c ./config.yaml
otama_import -c ./config.yaml $filename > id.txt
otama_pull -c ./config.yaml
rm -f ./data/example.ldb
ruby make-database.rb
```

`otama_create_database`コマンドでテーブルを作って、`otama_import`コマンドで画像を（マスタへ）インポートして、`otama_pull`コマンドでローカルの検索インデックスを更新します。

`make-database.rb`は`otama_import`の出力(id.txt)から画像ファイル名と`otama_id`の対応表(./data/example.ldb)を構築しています。

## ウェブサービス起動

    rackup

ブラウザで http://localhost:9292/ にアクセスして表示されていれば成功です。
画像をクリックするとその画像をクエリに検索します。

ngnixで動かす場合、

    $ thin start --socket /dev/shm/example.socket -P ./thin.pid -d
    # $ thin stop -P ./thin.pid

とexample-webappをthinとUNIX Socketで起動して、以下のような設定でnginxを起動します。

```
upstream otama_upstream {
        server unix:/dev/shm/example.socket;
}

server {
        server_name example.net;
        access_log      /var/log/nginx/example.net.access.log;
	
        root   /path/to/example-webapp/public;
	
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP  $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
	
        location / {
                 proxy_pass http://otama_upstream;
        }
        location ~* \.(css|js|ico|gif|jpeg|jpg|png|html|json)(\?[0-9]+)?$ {
                if (-f $request_filename) {
                        expires 2h;
                        break;
                }
                if (!-f $request_filename) {
                        proxy_pass http://otama_upstream;
                        break;
                }
        }
}
```
