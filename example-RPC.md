[examples/rpc](https://github.com/nagadomi/otama/tree/master/examples/rpc) にRPCサーバーの例があります。

とりあえず作ってみた、程度のものです。
`otama_server.rb`がサーバーで、`otama_client.rb`がクライアントのクラス例です。

## 必要なライブラリのインストール

    sudo bundle install

## 起動 & テスト実行

    bundle install
    thin start -p 4568 -P ./thin.pid -d
    ruby test.rb
    thin stop -P ./thin.pid
