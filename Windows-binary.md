[release 0.7.0](https://github.com/nagadomi/otama/releases/tag/v0.7.0) に Microsoft Visual C++ 用の Win32バイナリ配布パッケージがあるのでダウンロードしてください。

実行には、[Visual Studio 2013 の Visual C++ 再頒布可能パッケージ](http://www.microsoft.com/ja-jp/download/details.aspx?id=40784)のインストールが必要です。

アプリケーションをビルドする場合、`include`をインクルードパス、`lib`をライブラリパス、`bin`を実行可能パス(PATH)に含めてください。`bin/share`ディレクトリは、必ず`libotama-0.dll`の直下にあるようにしてください。
