[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

```
⚠ "OS X" and "Mac OS" are legacy terms of former versions of the Apple OS! ⚠
```

# Compiling On macOS
To compile Cockatrice on macOS you need to first install the dependencies with [Homebrew](http://brew.sh/)

For just Cockatrice: `brew install cmake protobuf qt5 git`.

For both Cockatrice & Servatrice: `brew install cmake protobuf qt5 git libgcrypt --with-mysql`. Note that this requires compiling mysql, which can take a long time. It may be easier to use the servatrice docker container instead.

Use Git to download the source code:
```bash
cd ~
git clone https://github.com/Cockatrice/Cockatrice
cd Cockatrice
```

To build, you'll need to tell CMake where QT5 is located. This will be something like `/usr/local/Cellar/qt5/5.6.0` The exact version number may differ, check the version you have installed.
```bash
mkdir build
cd build
QT5_DIR="/usr/local/Cellar/qt5/5.6.0"
cmake .. -DWITH_SERVER=0 -DCMAKE_PREFIX_PATH=$QT5_DIR/  # Use -DWITH_SERVER=1 to include servatrice.
make -j2
make package
open Cockatrice*.dmg
```
> If your system has more than 2 CPU threads, you can replace `make -j2` with `make -j[N]`
> where `[N]` is the number of CPU threads your computer has. This can speed up compilation considerably.

You can then install the application from the dmg as normal.

## About using Qt's official packages
If you plan to use Qt's official packages from https://www.qt.io/download-open-source/ to build servatrice, you'll get an error when building the package. This is due to the fact that the Qt's Mysql plugin is built with an hardcoded path that needs to be fixed depending on where MySql / MariaDB has been installed on your box.

Example: if you installed MariaDB using Homebrew, you can fix the plugin running this command:
```bash
install_name_tool -change \
    /opt/local/lib/mysql55/mysql/libmysqlclient.18.dylib \
    /usr/local/lib/libmysqlclient.18.dylib \
    /Users/foo/Qt/5.5/clang_64/plugins/sqldrivers/libqsqlmysql.dylib 
```

This command will fix the `qsqlmysql` plugin pointing it from the old, hardcoded path in `/opt/` to the correct path in `/usr/local/`.