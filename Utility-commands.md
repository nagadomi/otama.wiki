付属コマンドの説明。

## otama_create_database
マスタ側データベースのテーブルを作成します。既にある場合は何もしません。

    otama_create_database -c otama.yaml

`-c`オプションで設定ファイルを指定します。

## otama_drop_database
マスタ側データベースのテーブルを破棄します。確認なくdrop tableするため使用には注意してください。

    otama_drop_database -c otama.yaml

`-c`オプションで設定ファイルを指定します。

## otama_drop_index
ローカル側検索用データ構造を破棄します。`otama_pull`で再構築されます。

    otama_drop_index -c otama.yaml

`-c`オプションで設定ファイルを指定します。

## otama_vacuum_index
ローカル側検索用データを最適化（データサイズ縮小など)します。例えば、LevelDBを使っているドライバではCompactRangeが実行されます。ドライバによっては何もしません。

    otama_vacuum_index -c otama.yaml

`-c`オプションで設定ファイルを指定します。

## otama_import
データの一括登録を行います。今のところDBI側のbulk insertのような機能は使っていませんが、ファイル読み込みや特徴抽出を並列処理するので、`otama_insert`で逐次登録するよりは速いです。

    otama_import -c otama.yaml filelist.txt > id.txt

`-c`オプションで設定ファイルを指定します。次の引数では、登録する画像ファイルを記述したテキストファイルを指定します。

    /home/piyo/images/piyo.jpg
    /home/piyo/images/foo.png
    /home/piyo/images/bar.gif

のようなファイルです。1行がスペース区切りの場合は、1カラム目を無視します。

    1 /home/piyo/images/piyo.jpg
    1 /home/piyo/images/foo.png
    2 /home/piyo/images/bar.gif

この形式は、`otama_lmca_train`で指定するラベル付きデータファイルとの互換性のために用意されています。

出力は標準出力に出されるのでファイルにリダイレクトしてください。
出力は次のようなフォーマットです。

    [otama_id] [source filename]

実際には、次のような出力です。

    a03651753294d13e6868307283aed0908e20e2a0 ./ukbench/full/ukbench00000.jpg
    4e3e37fe73db5e61063e684839daf660f59bed26 ./ukbench/full/ukbench00001.jpg
    5a9770eb4539b577e1abf57beca0d5487756280e ./ukbench/full/ukbench00002.jpg
    839093c94b411a23a064bd948dc4d73320ccfa9b ./ukbench/full/ukbench00007.jpg

一括登録後に出力からアプリケーションデータへの関連付けを行なってください。出力は入力ファイルと同じ順序にはならないので、キーが必要な場合はファイル名に含めてください。

## otama_pull
マスタ側データベースからローカル側検索用データ構造にデータを取り込みます。otamaにinsert/removeしたデータはpullを行うまで検索結果に反映されている保証はありません。今のところ全てのドライバは追記しかしないので、インデックス再構築のようなコストはかかりません。

    otama_pull -c otama.yaml

`-c`オプションで設定ファイルを指定します。

マルチプロセスに対応していないドライバでは、他のプロセスが同じnamespaceのドライバを開いている場合、このコマンドは失敗します。この場合、ウェブアプリケーション実行中にcronで横から`otama_pull`するような運用はできません。ドライバを開いているプロセスに対して何らかのメッセージを送ってpullさせるようにしてください。LevelDBを使っているドライバがこれに該当します。

## otama_search
検索を実行します。

    otama_search -c config.yaml -n 10 path/to/query-image-file

`-c`オプションで設定ファイルを指定します。`-n`オプションで検索結果の最大件数を指定します。次のオプションでクエリの画像ファイルを指定します。

出力は次のようなフォーマットです。

    [
    	{ "id": "a03651753294d13e6868307283aed0908e20e2a0", "value": {"similarity": 1.000000e+00} },
    	{ "id": "5a9770eb4539b577e1abf57beca0d5487756280e", "value": {"similarity": 1.976278e-01} },
    	{ "id": "4e3e37fe73db5e61063e684839daf660f59bed26", "value": {"similarity": 1.659371e-01} },
    	{ "id": "d4e0ee80a3746c6b450a3ce3ddce9c211b93cc60", "value": {"similarity": 8.600520e-02} },
    	{ "id": "bce34bca2d1c63b01560b1118f783b3e8518871d", "value": {"similarity": 3.542917e-03} },
    	{ "id": "839093c94b411a23a064bd948dc4d73320ccfa9b", "value": {"similarity": 3.487851e-03} }
    ]

ドライバopen時のオーバーヘッドがあるため、このコマンドで検索実行時間のベンチマークはしないでください。