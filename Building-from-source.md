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
leveldb-develがEPELにしかないのでEPLEを有効にします。

    curl -O http://ftp-srv2.kddilabs.jp/Linux/distributions/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
    sudo rpm -ivh epel-release-6-8.noarch.rpm
    sudo yum -y install libpng-devel giflib-devel libjpeg-devel
    sudo yum -y install openssl-devel leveldb-devel sqlite-devel libyaml-devel

##### PostgreSQLを使う場合
    sudo yum -y install postgresql-devel

##### MySQLを使う場合
    sudo yum -y install mysql-libs mysql-devel

### FreeBSD 9.2

##### ビルドツール
gcc4.2はコンパイル時に Internal Error が出るので、新しめのgccを入れておきます。
Clangのシステム(FreeBSD 10系)でも、ClangはOpenMPに対応していないのでgccをインストールします。

    sudo pkg_add -r automake autoconf libtool wget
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

### nvのビルド・インストール
画像処理や数値計算のライブラリ nv をインストールします。ライセンスなどの理由でOpenSSLとリンクしたくない場合は、`configure`に`--disable-openssl`オプションを付けると、ハッシュ値の計算などを組み込みの関数で行うようになります（ただし性能は悪くなります）。

    curl -OJL https://github.com/nagadomi/nv/archive/v2.1.4.tar.gz
    tar -xzvf nv-2.1.4.tar.gz
    cd nv-2.1.4
    ./autogen.sh
    ./configure
    make
    sudo make install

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
