Ready-to-install dev builds of cockatrice are hosted on [bintray.com](https://bintray.com/cockatrice/Cockatrice/Cockatrice-git/#files).

This page has instructions on compiling your own version from source if you don't want to use a pre-built version.

* [Linux](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-linux)
 - [Ubuntu 14.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-14xx)
 - [Ubuntu 16.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-16xx)
 - [Arch Linux](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#arch-linux)
 - [Fedora / CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#fedora--centos-linux)
 - [Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#debian-linux)
 - [Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#gentoo-linux)
 - [Sabayon](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#sabayon-linux)
<br><br>
* [OS X (Mac)](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-os-x)
<br><br>
* [Windows](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#on-windows)<br>
 - [Required Software](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#required-software)
 - [Compiling Protobuf](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-protobuf)
 - [Compiling Cockatrice](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-cockatrice)

<br>

***


## On Windows
03/5/2016

The windows compiling instructions have been tested successfully using a Windows 7 SP1 OR Windows 10 computer when using  Visual Studio 2015 community edition.  When using a Visual Studio version other than 2015 you will need to substitute the correct version number in place of apps/commands that contain 2015 in the instructions listed below. Also, Qt only supports Visual Studio 2015 starting at version 5.6.  I believe the command line build instructions below should work for Visual Studio 2013 (Desktop Edition) but has not been tested using that version of Visual Studios.  Building of the client has been tested using Visual Studio 2010, 2013 and 2015 and has been verified to work when using the IDE (GUI) across all editions.  

Use [this](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice/e4d3d6217cd3683c0e28ff2adbae792af24a630f#on-windows) guide if you wish to compile from source using the IDE (GUI).

#### Required Software
01. [Visual Studio](https://go.microsoft.com/?linkid=9832280)

    > 2015 Community edition is recommended. 
    > When installing, you need to select "Custom" under the type of installation. On the next screen, expand the Programming Languages" section at the top of the features list, and check "Visual C++". It is NOT checked by default. 

02. [Qt libraries](https://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe)

    > You only need to install Qt->Qt5.6->msvc2015 32-bit

03. [CMake](https://cmake.org/files/v3.6/cmake-3.6.1-win32-x86.zip) 

    > Choose to add CMake to the System path for all users.

04. [GitHub for Windows](https://github.com/git-for-windows/git/releases/download/v2.7.2.windows.1/Git-2.7.2-32-bit.exe)

    > During installation select the defaults with the exception of "Use Git from the Windows Command Prompt" and "Use Windows default console window".

05. [Nullsoft Scriptable Install System ](https://prdownloads.sourceforge.net/nsis/nsis-3.0b1-setup.exe?download)
06. [GnuWin zLib](http://gnuwin32.sourceforge.net/downlinks/zlib.php)

    > There's an known bug in the gnuwin32's zlib package.<br>(https://sourceforge.net/p/gnuwin32/bugs/169/)<br>To resolve edit c:\program files (x86)\GnuWin32\include\zconf.h with admin rights.<br>At line #287 and change `#if 1` to `#ifdef HAVE_UNISTD_H`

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
02. Execute the following commands from inside the shell window (Note: it may take some time for the upgrade process to complete. Check to make sure c:\protobuf\vsprojects\libprotobuf.vcxproj exists before executing the msbuild commands):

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

## On OS X
To compile Cockatrice on OSX you need to first install the dependencies with [Homebrew](http://brew.sh/)

For just Cockatrice: `brew install qt5 cmake protobuf`.

For both Cockatrice & Servatrice: `brew install cmake protobuf libgcrypt qt5 --with-mysql`. Note that this requires compiling mysql, which can take a long time. It may be easier to use the servatrice docker container instead.

To build, you'll need to tell CMake where QT5 is located. This will be something like `/usr/local/Cellar/qt5/5.6.0` The exact version number may differ, check the version you have installed.
```
mkdir build
cd build
QT5_DIR="/usr/local/Cellar/qt5/5.6.0"
cmake .. -DWITH_SERVER=0 -DCMAKE_PREFIX_PATH=$QT5_DIR/  # Use -DWITH_SERVER=1 to include servatrice.
make -j
make package
open Cockatrice*.dmg
```

You can then install the application from the dmg as normal.

#### About using Qt's official packages
If you plan to use Qt's official packages from https://www.qt.io/download-open-source/ to build servatrice, you'll get an error when building the package. This is due to the fact that the Qt's Mysql plugin is built with an hardcoded path that needs to be fixed depending on where MySql / MariaDB has been installed on your box.
Example: if you installed MariaDB using Homebrew, you can fix the plugin running this command:
```
install_name_tool -change \
/opt/local/lib/mysql55/mysql/libmysqlclient.18.dylib \
/usr/local/lib/libmysqlclient.18.dylib \
/Users/foo/Qt/5.5/clang_64/plugins/sqldrivers/libqsqlmysql.dylib 
```
This command will fix the ```qsqlmysql``` plugin pointing it from the old, hardcoded path in ```/opt/``` to the correct path in ```/usr/local/```.

## On Linux
[Ubuntu 14.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#ubuntu-14xx) | [Arch](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#arch-linux) | [Fedora/CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#fedora--centos-linux) | [Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#debian-linux) | [Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#gentoo-linux) | [Sabayon](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#sabayon-linux) 

### Ubuntu 14.xx
These instructions have been tested on Ubuntu 14.04 LTS (Trusty Tahr).
You first need to install some prerequisite packages:
```bash
# This repository contains a recent version of cmake
sudo add-apt-repository -y ppa:smspillaz/cmake-master
# Remove old cmake version
sudo apt-get -y purge cmake
# Update packages list
sudo apt-get update
# Install the needed prerequisites
sudo apt-get install -y git build-essential g++ cmake \
    libprotobuf-dev protobuf-compiler \
    qt5-default qttools5-dev qttools5-dev-tools \
    qtmultimedia5-dev libqt5multimedia5-plugins libqt5svg5-dev libqt5sql5-mysql
```

Then, grab the cockatrice source code and create a directory to host the build:
```bash
# Get a copy of Cockatrice's source code
git clone git://github.com/Cockatrice/Cockatrice
# Create a directory to host the build process
cd Cockatrice
mkdir build
cd build
```

Now, configure the build and create a deb package
```bash
# Configure the build
cmake .. -DWITH_SERVER=1
# Alternatively, if you want to create a debug build to troubleshoot issues:
# cmake .. -DWITH_SERVER=1 -DCMAKE_BUILD_TYPE=Debug

# Compile Cockatrice and build a debian package
make package -j2
```

At last, install the package. Currently the appmenu-qt5 package is broken on ubuntu 14.xx (https://bugs.launchpad.net/appmenu-qt5/+bug/1380702), so you want to remove it in order to get working hotkeys.
```bash
# Install the package
sudo dpkg -i Cockatrice*.deb
# Hotkeys are currently broken for Qt5 apps on ubuntu
# (see bug: https://bugs.launchpad.net/appmenu-qt5/+bug/1380702)
# The only current known workaround is to remove the problematic package 
sudo apt-get remove appmenu-qt5
```

### Ubuntu 16.xx
This version of ubuntu is recent enough to provide up-to-date dependencies,
so you won't need to add any external repository. Just ensure you installed
all the prerequisite packages:

You first need to install some prerequisite packages:
```bash
# Update packages list
sudo apt-get update
# Install the needed prerequisites
sudo apt-get install -y git build-essential g++ cmake \
    libprotobuf-dev protobuf-compiler \
    qt5-default qttools5-dev qttools5-dev-tools \
    qtmultimedia5-dev libqt5multimedia5-plugins libqt5svg5-dev \
    libqt5sql5-mysql libqt5websockets5-dev
```

Then, grab the cockatrice source code and create a directory to host the build:
```bash
# Get a copy of Cockatrice's source code
git clone git://github.com/Cockatrice/Cockatrice
# Create a directory to host the build process
cd Cockatrice
mkdir build
cd build
```

Now, configure the build and create a deb package
```bash
# Configure the build
cmake .. -DWITH_SERVER=1
# Alternatively, if you want to create a debug build to troubleshoot issues:
# cmake .. -DWITH_SERVER=1 -DCMAKE_BUILD_TYPE=Debug

# Compile Cockatrice and build a debian package
make package -j2
```

At last, install the package.
```bash
# Install the package
sudo dpkg -i Cockatrice*.deb
```

As with Ubuntu 14, hotkeys don't work by default, so you'll probably want to disable the menu integration in order to enable them.
```bash
sudo apt-get remove appmenu-qt5
```

### Arch Linux
Cockatrice is available compiled with Qt5 in the AUR as [cockatrice-git](https://aur.archlinux.org/packages/cockatrice-git/)

### Fedora / CentOS Linux
An unofficial Fedora build maintained by @subpop is [available on copr](https://copr.fedoraproject.org/coprs/linkdupont/fedora-link-extras/package/cockatrice/). You can also compile with the instructions below:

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
sudo yum install epel-release
```

Next Install the dependencies

CentOS 6 :
```
sudo yum -y install wget qt5* cmake28 libgcrypt-devel
```

CentOS 7 :
```
sudo yum -y install wget qt5* cmake3 libgcrypt-devel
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
> On Fedora and CentOS 7, replace "cmake28 .." line above with "cmake3 .."


> If you would like to install the server along with the client replace the "cmake28 .." line above with "cmake28 -DWITH_SERVER=1 .."

Install the client/server components

`sudo make install`

The client will install to the /usr/local/bin/ folder. 
Icons for the client *should* be created in your Gnome Menu as well.

### Debian Linux
(lines starting with '#' must be executed as root, while the ones starting with '$' can be executed as normal users)
```
# apt-get install build-essential g++ cmake qt5-default qtbase5-dev-tools libprotobuf-dev protobuf-compiler git 
$ cd
$ git clone git://github.com/Cockatrice/Cockatrice
$ cd Cockatrice
$ mkdir build
$ cd build
$ cmake ..
$ make
# make install
```

NOTE: Cockatrice will require you to have a 3.10 or higher version of cmake. Current Debian stable repository has version 3.0.2 of cmake in it. The rest of the packages work on their supported version of current Debian stable release, so you might want to install them first and install cmake separately after that (I recommend this). 

You will need to enable testing repository in order to install a cmake version that works with Cockatrice. Edit your '/etc/apt/sources.list' file and add the following lines.

```
deb http://ftp.us.debian.org/debian/ stretch main contrib 
deb-src http://ftp.us.debian.org/debian/ stretch main contrib 
```

Once you're done with that, update apt-get to download the package lists from testing repository.

```
# apt-get update
```

Now you can install a suitable version of the cmake package.
```
# apt-get install cmake
```

### Gentoo Linux
Emerge qt5-meta and libprotobuf and you should be ready to compile
```
sudo emerge -av qt5-meta libprotobuf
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

 * `-DWITH_SERVER=1` Build the server. Requires `dev-qt/qtwebsockets`.
 * `-DWITH_CLIENT=0` Do not build the client
 * `-DWITH_ORACLE=0` Do not build Oracle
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
`[N]` being the amount of CPU threads + 1 or whatever number you set in your `make.conf` under the `MAKEOPTS` flag.

### Sabayon Linux
Install `qtcore`, `qtmultimedia` and `protobuf` and you should be ready to compile.

Note that Sabayon does not have `gcc` or `cmake` installed by default, so you'll need to install those as well.
```
# equo i -av dev-qt/qtcore:5 dev-qt/qtmultimedia:5 dev-libs/protobuf dev-util/cmake sys-devel/gcc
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

 * `-DWITH_SERVER=1` Build the server (See note below!)
 * `-DWITH_CLIENT=0` Do not build the client
 * `-DWITH_ORACLE=0` Do not build Oracle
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
`[N]` being the amount of CPU threads + 1 or whatever number you set in your `make.conf` under the `MAKEOPTS` flag.

**NOTE:** With the addition of websockets to Servatrice, a dependency on `qtwebsockets` was added. This package is not provided by Sabayon in the Entropy repos. See [this issue](https://bugs.sabayon.org/show_bug.cgi?id=5245) for progress on getting it added.

Before continuing, read [this wiki page](https://wiki.sabayon.org/?title=HOWTO:_Safely_mix_Entropy_and_Portage).
Mixing Entropy and Portage is not recommended except for advanced users, and doing so can cause serious issues if you aren't careful.

The package can be installed from Portage:
```
equo up
equo i -av dev-qt/qtcore:5 dev-qt/qtnetwork:5
emerge --sync
emerge dev-qt/qtwebsockets --nodeps
equo rescue spmsync
equo dt
```