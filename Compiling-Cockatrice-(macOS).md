[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

```
⚠ "OS X" and "Mac OS" are legacy terms of former versions of the Apple OS! ⚠
```

# Compiling On macOS

1) To compile Cockatrice on macOS you need to first **install the dependencies manager**, [Homebrew](http://brew.sh/).

2) Install the dependencies:
    - Cockatrice: **`brew install cmake protobuf qt5 git`**
    - Cockatrice & Servatrice: **`brew install cmake protobuf qt5 git libgcrypt --with-mysql`**
        - Note that this requires compiling mysql, which can take a long time. It may be easier to use the servatrice docker container instead.

3) Download the Cockatrice source code:
```bash
cd ~
git clone https://github.com/Cockatrice/Cockatrice
cd Cockatrice
```

4) Determine the location of Qt on your system.
    - **`ls /usr/local/Cellar/qt/`** will give you a number (5.9.2, 5.12.1, etc.)

5) 
```bash
mkdir build
cd build
QT5_DIR="/usr/local/Cellar/qt/NUMBER_FOUND_IN_STEP_4"
cmake .. -DWITH_SERVER=0 -DCMAKE_PREFIX_PATH=$QT5_DIR/  # Use -DWITH_SERVER=1 to include servatrice.
make -j
make package
open Cockatrice*.dmg
```

You can then install the application from the dmg as normal.

**ADVANCED**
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