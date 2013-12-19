# ソースコードからのビルド

## ビルド環境の準備

ビルドに必要なものをインストールします。自分の環境に必要なものだけ入れてください。

### Debian/Ubuntu

##### ビルドツール
    sudo apt-get install gcc g++ make autoconf automake libtool

##### 依存ライブラリ
    sudo apt-get install libpng-dev libjpeg-dev libgif-dev
    sudo apt-get install libssl-dev libyaml-dev libsqlite3-dev libleveldb-dev

##### PostgreSQLを使う場合
    sudo apt-get install libpq-dev

##### MySQLを使う場合
    sudo apt-get install libmysqlclient-dev

### CentOS 6

##### ビルドツール
    sudo yum -y install make gcc gcc-c++ autoconf automake libtool

##### 依存ライブラリ
leveldb-develがEPELにしかないのでEPELを有効にします。

    curl -O http://ftp-srv2.kddilabs.jp/Linux/distributions/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
    sudo rpm -ivh epel-release-6-8.noarch.rpm
    sudo yum -y install libpng-devel giflib-devel libjpeg-devel
    sudo yum -y install openssl-devel leveldb-devel sqlite-devel libyaml-devel

##### PostgreSQLを使う場合
    sudo yum -y install postgresql-devel

##### MySQLを使う場合
    sudo yum -y install mysql-libs mysql-devel

### FreeBSD 9.2 RELEASE

##### ビルドツール
gcc4.2はコンパイル時に Internal Error が出るので、新しめのgccを入れておきます。
Clangのシステム(FreeBSD 10系)でも、ClangはOpenMPに対応していないのでgccをインストールします。

    sudo pkg_add -r automake autoconf libtool
    sudo pkg_add -r gcc49

ビルド周りの環境変数を設定します。

    setenv CC gcc49
    setenv CXX g++49
    setenv C_INCLUDE_PATH /usr/local/include
    setenv CPLUS_INCLUDE_PATH /usr/local/include
    setenv LIBRARY_PATH /usr/local/lib:/usr/local/lib/gcc49
    setenv LD_LIBRARY_PATH /usr/local/lib/gcc49

LD_LIBRARY_PATHにコンパイルに使ったgccのライブラリパスを設定しないと、実行時にシステムのlibgompを読んでエラーが出ます。

##### 依存ライブラリ
    sudo pkg_add -r png jpeg giflib-nox11
    sudo pkg_add -r libyaml sqlite3 leveldb

##### PostgreSQLを使う場合
    sudo pkg_add -r postgresql90-client

##### MySQLを使う場合
    sudo pkg_add -r mysql55-client

### OS X Mountain Lion

##### ビルドツール
Command Line Tools for XCodeとhomebrewはインストール済みとします。システムのClangはOpenMPが使えないのと、apple-gcc42は想定しているオプションと非互換があるので、gcc48をインストールします。

    brew install autoconf automake libtool
    brew tap homebrew/versions
    brew install gcc48

ビルド周りの環境変数を設定します。

    export CC=gcc-4.8
    export CXX=g++-4.8

##### 依存ライブラリ
    brew install libpng jpeg giflib
    brew install leveldb libyaml

## otamaのビルド・インストール

### eiioのビルド・インストール
画像の読み込みライブラリ eiio をインストールします。ライセンスなどの理由でgiflibとリンクしたくない場合は、`configure`に`--disable-gif`オプションを付けるとGIFサポートを無効にできます。

    curl -OJL https://github.com/nagadomi/eiio/archive/v0.5.6.tar.gz
    tar -xzvf eiio-0.5.6.tar.gz
    cd eiio-0.5.6
    ./autogen.sh
    ./configure
    make
    sudo make install
    sudo ldconfig

### nvのビルド・インストール
画像処理や数値計算のライブラリ nv をインストールします。ライセンスなどの理由でOpenSSLとリンクしたくない場合は、`configure`に`--disable-openssl`オプションを付けると、ハッシュ値の計算などを組み込みの関数で行うようになります（ただし性能は悪くなります）。

    curl -OJL https://github.com/nagadomi/nv/archive/v2.1.4.tar.gz
    tar -xzvf nv-2.1.4.tar.gz
    cd nv-2.1.4
    ./autogen.sh
    ./configure
    make
    sudo make install
    sudo ldconfig

### otamaのビルド・インストール
otamaをインストールします。make checkでotamaのテストが走ります。

    curl -OJL https://github.com/nagadomi/otama/archive/v0.7.0.tar.gz
    tar -xzvf otama-0.7.0.tar.gz
    cd otama-0.7.0
    ./autogen.sh
    ./configure
    make
    make check
    sudo make install
    sudo ldconfig

#### configureで指定できるオプション

##### --with-ruby=[ruby]
otamaのRuby拡張ライブラリのターゲットとするRubyインタプリタを指定します。ruby19などコマンド名にバージョンが入っている場合は、`--with-ruby=ruby19` と指定してください。

またRuby拡張ライブラリのビルドには、Rubyのヘッダファイルやmkmfが必須なので `ruby-dev`などの開発パッケージをあらかじめインストールしておいてください。

##### --without-ruby
otamaのRuby拡張を無効にします。

##### --with-arch=[arch name]
生成されるバイナリのターゲットCPUを指定します。`native`、`generic`、またはgccの-marchオプションで指定可能な値を指定します。

デフォルトは`native`になっています。`native`だとコンパイルした環境のCPUで使える命令は使うので、異なるCPUでは動かないバイナリが生成される場合があります。Debian Packageなど一般的な環境で動くバイナリを作る必要のある場合は`generic`を指定してください。ただし、`generic`を指定した場合、一部のドライバで性能が著しく低下します。

Aamazon EC2やVPSなどの仮想環境において、`--with-arch=native`だと動かないことがあるようです。これはgccから見えているCPUの命令セットとVirtual Machineが実行できる命令セットに不整合があるためAVXなど新しいめの命令を使ってコンパイルされたバイナリが動かないという症状のようです。

- コンパイル時に`no such instruction`エラーが出る
- 実行時に`Illegal Instruction`例外が出る

場合は、eiio、nv、otama、それぞれの`configure`で `--with-arch=corei7`や`--with-arch=core2` など互換性のある下位のCPUを指定してみてください。

##### --enable-popcnt
Intel/AMD CPUのPOPCNT命令を有効にします。Intel CPUの場合、`--with-arch`オプションでPOPCNTに対応しているアーキテクチャを指定すると自動で有効になっていますが、一部のAMD CPUでは、POPCNTが有効にならないので明示的に指定できるようにしています。POPCNT命令が使えると、一部のドライバの性能が4〜10倍程度よくなります。

##### --enable-pgsql
指定するとPostgreSQLのサポートが有効になります。otamaのビルドには`libpq`が必須になります。

otamaの設定で、

    database:
      driver: pgsql

と指定するとPostgreSQLのDBIが使われます。

##### --enable-mysql
指定するとMySQLのサポートが有効になります。otamaのビルドには`libmysqlclient`が必須になります。

otamaの設定で、

    database:
      driver: mysql

と指定するとMySQLのDBIが使われます。

##### --disable-sqlite3
指定するとSQLite3のサポート(デフォルト)が無効になります。

##### --disable-leveldb
指定するとLevelDBのサポート(デフォルト)が無効になります。`id`ドライバは、LevelDBを使った`bovw512k_iv_ldb`ではなくオンメモリ転置インデックスを使った`bovw512k_iv`のエイリアスに変わります。Otama KVS APIもなくなるので、exampleなどが動かなくなります。

##### --disable-openmp
指定するとOpenMPのサポート(デフォルト)が無効になります。OpenMPに対応していないコンパイラを使いたい場合や、otama側で並列処理をしてほしくない場合に指定します。ただし、指定すると全体的な性能が著しく低下します。

##### --enable-debug
デバッグ用のシンボルと実行時のアサーションを有効にし、コンパイラ最適化オプションを無効化します。デバッグ用。

#### Clangの環境について
OS XやFreeBSD 10などClangの環境が増えてきています。
いまのところotamaはClangには対応していません。理由はClangがOpenMPに対応していないからです。ClangにOpenMPの対応が入るとotama側も対応すると思います。

Clangの環境でgccを使ってotamaをビルドすると問題が出る場合があります。いまのところ気づいているのは、

- libyamlがFILE*を関数のインターフェースを使っているのでlibyamlとotamaで異なるC標準ライブラリをリンクしている場合にFILE構造体に互換性がなくstdioまわりが壊れる

です。libyamlもgccでコンパイルすれば解決すると思います。

他にLevelDBのC++ APIを使っている場合に、std::stringに互換性がないという問題もありましたが、これは対応済みです。(C APIを使うようにした)