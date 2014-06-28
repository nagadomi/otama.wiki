[examples/rpc](https://github.com/nagadomi/otama/tree/master/examples/rpc) にRPCサーバーの例があります。

`otama_server.rb`がサーバーで、`otama_client.rb`がクライアントのクラス例です。

## 必要なライブラリのインストール

    bundle install

## 起動 & テスト実行 & 停止

    bundle install
    thin start -p 4568 -P ./thin.pid -d
    ruby test.rb
    thin stop -P ./thin.pid

## API仕様
HTTPを通して要求/応答を行います。

### 要求

Otama Function|HTTP Method|Path|Parameters
--------|-----------|----|----------
Insert  | POST | / | file: 追加する画像データ(PNG/JPEG/GIF)を添付する
Remove  | DELETE | /\<otama_id\> | pathに削除するotama_idを指定する
Search  | POST | /search | file: クエリとなる画像データ(PNG/JPEG/GIF)を添付する / id: クエリとなるotama_idを指定する / string: クエリとなる特徴量文字列を指定する
Pull | POST | /pull |

### 応答
応答は、JSON形式で返します。

Key | Value
----|------
status| ステータスコード。200: 成功, 500: 設定や環境の問題など復旧不能なエラー。400: リクエストのパラメーターや形式によるエラー。
data | 応答内容

#### Insert時のdata内容

Key | Value
----|------
id  | 追加した画像に対するotama_id

#### Search時のdata内容

以下の要素を持つ配列を返します。配列は類似度の降順でソートされています。

Key | Value
----|------
id  | 結果画像のotama_id
value | ドライバ依存の追加データ。similarity: クエリと結果画像の類似度、など。