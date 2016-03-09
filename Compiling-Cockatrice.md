Ready-to-install dev builds of cockatrice are hosted on [bintray.com](https://bintray.com/cockatrice/Cockatrice/Cockatrice-git/#files).

This page has instructions on compiling your own version from source if you don't want to use a pre-built version.

* [Linux](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-linux)
 - [Ubuntu 12.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-12xx)
 - [Ubuntu 14.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-14xx)
 - [Arch Linux](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#arch-linux)
 - [Fedora / CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#fedora--centos-linux)
 - [Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#debian-linux)
 - [Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#gentoo-linux)
 - [Sabayon](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#sabayon-linux)
<br><br>
* [OS X (Mac)](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-os-x)
 - [with Homebrew](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-with-homebrew)
 - [with Macports](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-with-macports)
<br><br>
* [Windows](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-windows)<br>
 - [Required Software](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#required-software)
 - [Compiling Protobuf](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-protobuf)
 - [Compiling Cockatrice](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-cockatrice)
 - [Configuring Visual Studio to allow debugging inside the IDE (GUI)](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#configuring-visual-studio-to-allow-debugging-inside-the-ide-gui)
 - [Connecting and Configuring MariaDB (for use with Servatrice)](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#connecting-and-configuring-mariadb-for-use-with-servatrice)

<br>

***


## On Windows
03/5/2016

The windows compiling instructions have been tested successfully using a Windows 7 SP1 OR Windows 10 computer when using  Visual Studio 2015 community edition.  When using a Visual Studio version other than 2015 you will need to substitute the correct version number in place of apps/commands that contain 2015 in the instructions listed below. Also, Qt only supports Visual Studio 2015 starting at version 5.6.  I believe the command line build instructions below should work for Visual Studio 2013 (Desktop Edition) but has not been tested using that version of Visual Studios.  Building of the client has been tested using Visual Studio 2010, 2013 and 2015 and has been verified to work when using the IDE (GUI) across all editions.  

Use [this](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice/e4d3d6217cd3683c0e28ff2adbae792af24a630f#on-windows) guide if you wish to compile from source using the IDE (GUI).

#### Required Software
01. [Visual Studio](https://go.microsoft.com/?linkid=9832280)

    > 2015 Community edition is recommended

02. [Qt libraries](http://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe)

    > You only need to install Qt->Qt5.6->msvc2015 32-bit

03. [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.2-win32-x86.exe) 

    > Choose to add CMake to the System path for all users.

04. [GitHub for Windows](https://github.com/git-for-windows/git/releases/download/v2.7.2.windows.1/Git-2.7.2-32-bit.exe)

    > During installation select the defaults with the exception of "Use Git from the Windows Command Prompt" and "Use Windows default console window".

05. [Nullsoft Scriptable Install System ](http://prdownloads.sourceforge.net/nsis/nsis-3.0b1-setup.exe?download)
06. [GnuWin zLib](http://gnuwin32.sourceforge.net/downlinks/zlib.php)

    > There's an known bug in the gnuwin32's zlib package.<br>(http://sourceforge.net/p/gnuwin32/bugs/169/)<br>To resolve edit c:\program files (x86)\GnuWin32\include\zconf.h with admin rights.<br>At line #287 and change `#if 1` to `#ifdef HAVE_UNISTD_H`

07. [OpenSSL for Windows](http://slproweb.com/products/Win32OpenSSL.html)

    > Win32 Open-SSL (**NOT** Light version)

08. [MariaDB Database Server](https://downloads.mariadb.org/interstitial/mariadb-10.1.12/win32-packages/mariadb-10.1.12-win32.msi/from/http%3A//nyc2.mirrors.digitalocean.com/mariadb/) (only needed for servatrice, install x86 **NOT** x64)

    > As of this writing version 10.1.12 of the server has been tested.

09. [Powershell Version 4.0](http://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx)

    > Windows 7,8,2008R2 & 2012 (8.1,10 & 2012R2 Powershell version 4.0 is built in)

___

#### Compiling Protobuf
As protobuf does neither provide an installer nor the libraries needed for Cockatrice, you have to build those with Visual Studio from the protobuf sources.

01. Open the MSBuild Command Prompt for VS2015.
02. Execute the following commands from inside the shell window:

 ```
"c:\Program Files (x86)\Git\bin\git.exe" clone -b v2.6.1 https://github.com/google/protobuf c:\protobuf
"C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe" /upgrade c:\protobuf\vsprojects\protobuf.sln
copy /Y C:\protobuf\src\google\protobuf\stubs\hash.h C:\protobuf\src\google\protobuf\stubs\hash.tmp
echo #define _SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS 1 > C:\protobuf\src\google\protobuf\stubs\hash.h
type C:\protobuf\src\google\protobuf\stubs\hash.tmp >> C:\protobuf\src\google\protobuf\stubs\hash.h
del /F C:\protobuf\src\google\protobuf\stubs\hash.tmp
msbuild c:\protobuf\vsprojects\libprotobuf.vcxproj /p:Configuration=Release
msbuild c:\protobuf\vsprojects\libprotobuf-lite.vcxproj /p:Configuration=Release
msbuild c:\protobuf\vsprojects\libprotoc.vcxproj /p:Configuration=Release
msbuild c:\protobuf\vsprojects\protoc.vcxproj /p:Configuration=Release
 ```

If all goes well each should compile successfully.  You can now close the MSBuild Command Prompt for VS2015.

___
#### Compiling Cockatrice
01. Open the MSBuild Command Prompt for VS2015.
02. Execute the following commands from inside the shell window:

 ```
 "c:\Program Files (x86)\Git\bin\git.exe" clone https://github.com/Cockatrice/Cockatrice c:\Cockatrice
mkdir c:\Cockatrice\build
cd c:\Cockatrice\build
cmake -DWITH_SERVER=1 -DCMAKE_PREFIX_PATH="C:\Qt\5.6\msvc2015\lib\cmake;C:\protobuf\src;C:\protobuf\vsprojects\Release" ..
msbuild C:\Cockatrice\build\PACKAGE.vcxproj /p:Configuration=Release..
 ```

If all goes well each should compile successfully.  Once completed there will be an executable installer file located under the C:\Cockatrice\build directory. You can now close the MSBuild Command Prompt for VS2015.

___
#### Configuring Visual Studio to allow debugging inside the IDE (GUI)

01. [Follow the Compiling Protobuf instructions](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-protobuf) 

    > Replace all instances of the word Release with Debug in the various commands.

02. [Follow the Compiling Cockatrice instructions](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-cockatrice)

    > Replace all instances of the word Release with Debug in the various commands.

03. Start Visual Studio and open the Cockatrice.sln project located under C:\Cockatrice\build
04. Choose "Debug" in the Solutions Configurations drop down along the top toolbar.
05. Right click and choose build for the following projects in the solutions explorer along the right:

    > INSTALL

06. Copy all the d.dll files of the folder "C:\Cockatrice\build\Release" to each of the following folders:

    > "C:\Cockatrice\build\cockatrice\Debug", "C:\Cockatrice\build\oracle\Debug", "C:\Cockatrice\build\servatrice\Debug"

You should now be able to execute either the cockatrice application, oracle application, or servatrice application from with in the Visual Studio IDE (GUI) by right clicking on the appropriate solutions explorer project, highlight the debug right click menu option and select the start new instance sub menu item.  

**Note**: If you ever remove the "Debug" sub directories under the build folder paths mentioned above in step 06 you will need to recopy the files to the appropriate locations in order for things to operate properly again.

**Note**: You should now also be able to see debug output inside the Visual Studio output window during the execution of the application.
___
#### Connecting and Configuring MariaDB (for use with servatrice)

**THESE INSTRUCTIONS ARE NO LONGER NEEDED AFTER VERSION [cbea432].  IF YOU ARE ATTEMPTING TO RUN A SERVATRICE SERVER IN WINDOWS AND WISH TO CONNECT IT TO A DATABASE IT IS HIGHLY RECOMMENDED TO UPGRADE TO VERSION [cbea432] OR NEWER.**

_This section will be removed once the official stable release contains the commits from version [cbea432]._

First you will need to copy the mysql libraries that are included with the installer into the windows directory.
Copy the file libmysql.dll from the {MariaDB-Install-Diretory}\lib directory to C:\Windows directory.

    Default install path for MariaDB [ %ProgramFiles(x86)%\MariaDB 10.1\ ]

Next copy the Qt database drivers from the Qt versions installation folder to the cockatrice plugins\sqldrivers directory.

 * _**Note** If you did not compile servatrice from source you may need to install Qt in order to obtain the needed Qt database drivers._
The files you are looking for should be named:

         qsqlite.dll, qsqlmysql.dll, qsqlpsql.dll

Finally set the sql mode.  Edit the my.ini file and remove the "STRICT_TRANS_TABLES" text from the sql-mode line.

    my.ini file can be found in [ %ProgramFiles(x86)%\MariaDB 10.1\data\ ] 
    The line should look like this: sql_mode="NO_ENGINE_SUBSTITUTION"

After the change is made, restart your PC.

Finally, edit your servatrice.ini and setup the [database] section accordingly.

 * _**Note**:  If you do not want to pass the "--config" option through command line to start servatrice, the servatrice.ini configuration file will need to be placed in the %LOCALAPPDATA%\Cockatrice\Servatrice\ folder._

___

## On OS X
You can compile cockatrice manually following the instructions in the [README](https://github.com/Cockatrice/Cockatrice#readme) after installing the dependencies.

#### Compiling with Homebrew
Cockatrice is available pre-compiled: `brew install homebrew/games/cockatrice`

If you'd like to do it yourself:

For just Cockatrice: `brew install qt5 cmake protobuf`.

For both Cockatrice & Servatrice: `brew install cmake protobuf libgcrypt qt5 --with-mysql`.

To build, you'll need to tell CMake where QT5 is located:
```
QT5_DIR=$(brew info --installed qt5 | grep "^$(brew --cellar qt5)" | cut -d' ' -f1)
cmake .. -DWITH_SERVER=0 -DWITH_CLIENT=1 -DCMAKE_PREFIX_PATH=$QT5_DIR/
```

#### Compiling with Macports
Macports has an unofficially-submitted cockatrice portfile in the native tree, and you can simply `sudo port install cockatrice`. Any issues should be directed to the macports maintainer before being raised here.

Note: For troubleshooting failed port installs due to Qt4 on OSX 10.6, check [#132](https://github.com/Cockatrice/Cockatrice/issues/132)

For manual compiling, install dependencies `sudo port install qt4-mac protobuf-cpp cmake`.

For servatrice, you also need to install `libgcrypt`.

#### About using Qt's official packages
If you plan to use Qt's official packages from http://www.qt.io/download-open-source/ to build servatrice, you'll get an error when building the package. This is due to the fact that the Qt's Mysql plugin is built with an hardcoded path that needs to be fixed depending on where MySql / MariaDB has been installed on your box.
Example: if you installed MariaDB using Homebrew, you can fix the plugin running this command:
```
install_name_tool -change \
/opt/local/lib/mysql55/mysql/libmysqlclient.18.dylib \
/usr/local/lib/libmysqlclient.18.dylib \
/Users/foo/Qt/5.5/clang_64/plugins/sqldrivers/libqsqlmysql.dylib 
```
This command will fix the ```qsqlmysql``` plugin pointing it from the old, hardcoded path in ```/opt/``` to the correct path in ```/usr/local/```.

## On Linux
[Ubuntu 12.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-12xx) | [Ubuntu 14.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-14xx) | [Arch](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#arch-linux) | [Fedora/CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#fedora--centos-linux) | [Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#debian-linux) | [Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#gentoo-linux) | [Sabayon](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#sabayon-linux) 

### Ubuntu 12.xx

Ubuntu Precise is quite old, so we'll stick on using Qt4 for this build.
First, install some prerequisite packages:
```
sudo apt-get update
sudo apt-get install -y build-essential g++ cmake \
    qtmobility-dev libprotobuf-dev protobuf-compiler libqt4-dev
```
Then, grab the cockatrice source code and create a directory to host the build:
```
# Get a copy of Cockatrice's source code
git clone git://github.com/Cockatrice/Cockatrice
# Create a directory to host the build process
cd Cockatrice
mkdir build
cd build
```

Now, configure the build and install
```
# Configure the build
cmake .. -DWITH_SERVER=1
# Compile Cockatrice
make -j2
# Install Cockatrice
sudo make install
```

If instead you want to try building on qt5, here's how to install some up-to-date cmake and qt packages:
```
# This repository contains cmake 3
sudo add-apt-repository -y ppa:george-edison55/precise-backports
# This repository contains Qt 5
sudo add-apt-repository -y ppa:beineri/opt-qt542
# Update packages
sudo apt-get update
# Install packages
sudo apt-get install -y build-essential g++ libsqlite3-dev\
    qt54base qt54webkit qt54tools qt54svg qt54multimedia \
    cmake cmake-data libprotobuf-dev protobuf-compiler
```

To tell cmake you want to use the Qt5 libraries:

``` cmake .. -DCMAKE_PREFIX_PATH=/opt/qt54/lib/cmake/```

To run servatrice with a database you will also need to install `libqt5sql5-mysql`

### Ubuntu 14.xx
These instructions have been tested on Ubuntu 14.04 LTS (Trusty Tahr).
You first need to install some prerequisite packages:
```
# Update packages list
sudo apt-get update
# Install the needed prerequisites
sudo apt-get install -y git build-essential g++ cmake \
    libprotobuf-dev protobuf-compiler \
    qt5-default qttools5-dev qttools5-dev-tools \
    qtmultimedia5-dev libqt5multimedia5-plugins libqt5svg5-dev libqt5sql5-mysql
```

Then, grab the cockatrice source code and create a directory to host the build:
```
# Get a copy of Cockatrice's source code
git clone git://github.com/Cockatrice/Cockatrice
# Create a directory to host the build process
cd Cockatrice
mkdir build
cd build
```

Now, configure the build and create a deb package
```
# Configure the build
cmake .. -DWITH_SERVER=1
# Compile Cockatrice and build a debian package
make package -j2
```

At last, install the package. Currently the appmenu-qt5 package is broken on ubuntu (https://bugs.launchpad.net/appmenu-qt5/+bug/1380702), so you want to remove it in order to get working hotkeys.
```
# Install the package
sudo dpkg -i Cockatrice*.deb
# Hotkeys are currently broken for Qt5 apps on ubuntu
# (see bug: https://bugs.launchpad.net/appmenu-qt5/+bug/1380702)
# The only current known workaround is to remove the problematic package 
sudo apt-get remove appmenu-qt5
```

### Arch Linux
Cockatrice is available compiled with Qt5 in the AUR as [cockatrice-git](https://aur.archlinux.org/packages/cockatrice-git/)

### Fedora / CentOS Linux
An unofficial Fedora build maintained by @subpop is [available on copr](http://copr.fedoraproject.org/coprs/linkdupont/fedora-link-extras/package/cockatrice/). You can also compile with the instructions below:

Start by installing the EPEL repository requirements

CentOS 6:
```
cd ~
sudo yum -y groupinstall "development tools"
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/${PROCARC}/epel-release-6-8.noarch.rpm
```
> Where $PROCARC is either x86 (for 32bit) or x86_64 (for 64bit)

CentOS 7 with Qt5:
```
cd ~
sudo yum -y groupinstall "development tools"
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/7/$HOSTTYPE/e/epel-release-7-5.noarch.rpm
```

Next Install the dependencies

CentOS 6 :
```
sudo yum -y install wget qt5* cmake28 libgcrypt-devel
```

CentOS 7 :
```
sudo yum -y install wget qt5* cmake libgcrypt-devel
```

Fedora 21:
```
sudo yum -y groupinstall "development tools"
sudo yum -y install wget qt5* c-development cmake libgcrypt-devel dh-autoreconf
```

Fedora 22:
```
sudo /usr/bin/dnf -y groupinstall "development tools"
sudo /usr/bin/dnf -y install wget qt5* cmake libgcrypt-devel dh-autoreconf gcc-c++
```


Download protobuf and compile

```
cd ~
git clone https://github.com/google/protobuf
cd protobuf
./autogen.sh
./configure
make
```
Install the protobuf components

`sudo make install`

Configure your linked libraries to locate protobuf

```
sudo echo "/usr/local/lib" >> /etc/ld.so.conf
sudo ldconfig
```

Download the Cockatrice source and compile

```
cd ~
git clone https://github.com/Cockatrice/Cockatrice
cd Cockatrice
mkdir build
cd build
cmake28 ..
make
```
> On Fedora and CentOS 7, replace "cmake28 .." line above with "cmake .."


> If you would like to install the server along with the client replace the "cmake28 .." line above with "cmake28 -DWITH_SERVER=1 .."

Install the client/server components

`sudo make install`

The client will install to the /usr/local/bin/ folder. 
Icons for the client *should* be created in your Gnome Menu as well.

### Debian Linux
(lines starting with '#' must be executed as root, while the ones starting with '$' can be executed as normal users)
```
# apt-get install qt-sdk build-essential qt4-dev-tools qtmobility-dev libprotobuf-dev protobuf-compiler libqtmultimediakit1 cmake git 
$ cd
$ git clone git://github.com/Cockatrice/Cockatrice
$ cd Cockatrice
$ mkdir build
$ cd build
$ cmake ..
$ make
# make install
```

For **Debian 8 (Jessie)**, you need to **exchange the first line** and use this instead:<br>
```
# apt-get install -y build-essential g++ cmake qtmobility-dev libprotobuf-dev protobuf-compiler
```

### Gentoo Linux
Emerge qt-meta and libprotobuf and you should be ready to compile
```
sudo emerge -av qt-meta libprotobuf
```
Then clone Cockatrice
```
git clone git://github.com/Cockatrice/Cockatrice && cd Cockatrice
```
Afterwards, you can create a build directory and cmake inside it
```
mkdir build && cd build
cmake [OPTIONS] ../
```
`[OPTIONS]` being:

 * `-DWITH_SERVER=1` Build the server
 * `-DWITH_CLIENT=0` Do not build the client
 * `-DWITH_ORACLE=0` Do not build Oracle
 * `-DWITH_QT4=1` Force compilation to use Qt4 instead of Qt5.
 * `-DCMAKE_BUILD_TYPE=Debug` Compile in debug mode. Enables extra logging output, debug symbols, and much more verbose compiler warnings.
 * `-DUPDATE_TRANSLATIONS=1` Configure `make` to update the translation .ts files for new strings in the source code. Note: Running `make clean` will remove the .ts files.

It is recommended to use `-DWITH_QT4=1` because the package qt-meta installs qt4.

When cmake finishes, it's all downhill from there:
```
make && make install
```
OPTIONAL: To speed up compiling use:
```
make -j[N]
```
`[N]` being the amount of CPU's + 1 or whatever number you set in your `make.conf` under the `MAKEOPTS` flag.

### Sabayon Linux
Install qtcore, qtmultimedia and protobuf and you should be ready to compile
```
# equo i -av dev-qt/qtcore:5 dev-qt/qtmultimedia:5 dev-libs/protobuf
```
Then clone Cockatrice
```
git clone git://github.com/Cockatrice/Cockatrice && cd Cockatrice
```
Afterwards, you can create a build directory and cmake inside it
```
mkdir build && cd build
cmake [OPTIONS] ../
```
`[OPTIONS]` being:

 * `-DWITH_SERVER=1` Build the server
 * `-DWITH_CLIENT=0` Do not build the client
 * `-DWITH_ORACLE=0` Do not build Oracle
 * `-DWITH_QT4=1` Force compilation to use Qt4 instead of Qt5. Install `dev-qt/qtcore:4` and `dev-qt/qtmultimedia:4` when using this flag.
 * `-DCMAKE_BUILD_TYPE=Debug` Compile in debug mode. Enables extra logging output, debug symbols, and much more verbose compiler warnings.
 * `-DUPDATE_TRANSLATIONS=1` Configure `make` to update the translation .ts files for new strings in the source code. Note: Running `make clean` will remove the .ts files.

When cmake finishes, it's all downhill from there:
```
make && make install
```
OPTIONAL: To speed up compiling use:
```
make -j[N]
```
`[N]` being the amount of CPU's + 1 or whatever number you set in your `make.conf` under the `MAKEOPTS` flag.