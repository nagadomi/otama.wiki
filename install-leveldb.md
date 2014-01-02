LevelDBパッケージのバージョンが1.5未満の場合は、otama側では対応していないので、最新のバージョンをインストールしてください。

[Downloads - leveldb](http://code.google.com/p/leveldb/downloads/list)

現時点の最新(1.15)でもMakefileがinstallに対応していないので、以下のパッチを当ててください。

[Issue 138:	install target would be useful in Makefile](https://code.google.com/p/leveldb/issues/detail?id=138)

    curl -OJL http://leveldb.googlecode.com/files/leveldb-1.15.0.tar.gz
    tar -xzvf leveldb-1.15.0.tar.gz
    cd leveldb-1.15.0 
    curl -o Makefile.patch [patch download url]
    patch -u < Makefile.patch
    make
    sudo make install
    sudo ldconfig

/usr/local にインストールされます。