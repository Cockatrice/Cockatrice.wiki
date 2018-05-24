[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

# Compiling On Linux
[Arch](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#arch-linux) | 
[CentOS](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#centos-linux) | 
[Debian](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#debian-linux) | 
[Fedora](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#fedora-linux) | 
[Gentoo](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#gentoo-linux) | 
[Raspberry Pi](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#raspberry-pi) |
[Sabayon](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#sabayon-linux) | 
[Ubuntu](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#ubuntu-linux) 

<br>

>**ToDo**:
>- Add freebsd (https://github.com/Cockatrice/Cockatrice/issues/2482)<br>
>"Just a note that I've added this to FreeBSD Ports and the Package for this is being built by the FreeBSD packaging system. Works great and does all the things."
>
> - Include flatpak hint: https://github.com/Cockatrice/Cockatrice/wiki/Unofficial-Developer-Builds#flatpak

<br>

## Arch Linux
You can compile the newest Cockatrice version on Archlinux by using the AUR package [cockatrice-client-git](https://aur.archlinux.org/packages/cockatrice-client-git/).
<br><br>

## CentOS Linux

#### Install the dependencies

*CentOS 6:*
```
cd ~
sudo yum -y groupinstall "development tools"
sudo rpm -Uvh http://dl.fedoraproject.org/pub/epel/6/${PROCARC}/epel-release-6-8.noarch.rpm
sudo yum -y install wget qt5* cmake28 libgcrypt-devel
```

*CentOS 7:*
```
cd ~
sudo yum -y groupinstall "development tools"
sudo yum -y install epel-release
sudo yum -y install wget qt5* cmake3 libgcrypt-devel mariadb-devel --skip-broken
```

#### Download protobuf and compile

```
cd ~
git clone https://github.com/google/protobuf
cd protobuf
./autogen.sh
./configure
make -j 4
```

#### Install the protobuf components

```
sudo make install
```

#### Configure your linked libraries to locate protobuf

```
sudo echo "/usr/local/lib" >> /etc/ld.so.conf
sudo ldconfig
```

#### Download the Cockatrice source and compile
> On *CentOS 6*, replace `cmake3 ..` line below with `cmake28 ..`<br>
If you would like to install the **server** along with the client replace the `cmake3 ..` line with `cmake3 -DWITH_SERVER=1 ..`

```
cd ~
git clone https://github.com/Cockatrice/Cockatrice
cd Cockatrice
mkdir build
cd build
cmake3 ..
make -j 4
```

#### Install the client/server components

```
sudo make install
```

The client will install to the `/usr/local/bin/` folder.<br>
Icons for the client *should* be created in your Gnome Menu as well.
<br><br>

## Debian Linux

#### Install dependencies:

```bash
sudo apt-get install build-essential g++ cmake \
    qt5-default qtbase5-dev-tools libprotobuf-dev \
    protobuf-compiler git
```

> On Debian Stretch (current testing release) you'll need 3 other packages:
> ```bash
> sudo apt-get install qttools5-dev-tools libqt5svg5-dev qtmultimedia5-dev
> ```

#### Download and build the sources:

```bash
git clone git://github.com/Cockatrice/Cockatrice
cd Cockatrice
mkdir build
cd build
cmake ..
make -j 4
sudo make install
```

>NOTE: Cockatrice will require you to have a 3.10 or higher version of `cmake`. The current Debian stable repository only has version 3.0.2 of `cmake`. The rest of the packages should work on their supported version of Debian stable, so you might want to install them first and install `cmake` separately after that (recommended). 
>
>You will need to enable the testing repository in order to install a `cmake` version that works with Cockatrice. Edit your `/etc/apt/sources.list` file and add the following lines.
>```
>deb http://ftp.us.debian.org/debian/ stretch main contrib 
>deb-src http://ftp.us.debian.org/debian/ stretch main contrib 
>```
>
>Once you're done with that, update `apt-get` to download the package lists from testing repository.
>```bash
>sudo apt-get update
>```
>
>Now you can install a suitable version of the `cmake` package.
>```bash
>sudo apt-get install cmake
>```
<br>

## Fedora Linux

Fedora 24 and up include Cockatrice packages in its [official repositories](https://apps.fedoraproject.org/packages/cockatrice) (maintained by [subpop](https://github.com/subpop)).<br>
They can be installed either through `dnf` or `GNOME Software`.

You can also compile with the instructions below:

#### Install the dependencies:

```bash
sudo dnf install cmake protobuf-devel qt5-qttools-devel qt5-qtsvg-devel qt5-qtmultimedia-devel zlib-devel sqlite-devel qt5-qtwebsockets-devel libappstream-glib desktop-file-utils wget hicolor-icon-theme gcc-c++
```

#### Download the Cockatrice source and compile

```bash
cd ~
git clone https://github.com/Cockatrice/Cockatrice
cd Cockatrice
mkdir build
cd build
cmake3 ..
make -j 4
```

#### Install the client/server components

```bash
sudo make install
```

The client will install to the /usr/local/bin/ folder.<br>
Icons for the client *should* be created in your Gnome Menu as well.
<br><br>

## Gentoo Linux

#### Install dependencies

Emerge `qt5-met` and `libprotobuf` and you should be ready to compile.

```bash
sudo emerge -av qt5-meta libprotobuf
```

>If compiling servatrice, you'll also need `dev-qt/qtwebsockets:5`.

#### Clone Cockatrice

```bash
git clone git://github.com/Cockatrice/Cockatrice
cd Cockatrice
```

#### Create a build directory and cmake inside it

```bash
mkdir build
cd build
cmake [OPTIONS] ../
```

#### When `cmake` finishes, it's all downhill from there:

```bash
make -j 4
make install
```
<br>

## Sabayon Linux

#### Install dependencies

Emerge `qtcore`, `qtmultimedia` and `protobuf` and you should be ready to compile.<br>
Sabayon does not have `gcc` or `cmake` installed by default, so you'll need to install those as well.

```bash
# as root:
equo i -av dev-qt/qtcore:5 dev-qt/qtmultimedia:5 dev-libs/protobuf dev-util/cmake sys-devel/gcc
```

>If compiling servatrice, you'll also need `dev-qt/qtwebsockets:5` and `dev-qt/qtsql:5`.

#### Clone Cockatrice

```bash
git clone git://github.com/Cockatrice/Cockatrice
cd Cockatrice
```

#### Create a build directory and cmake inside it

```bash
mkdir build
cd build
cmake ..
```

#### When `cmake` finishes, it's all downhill from there:

```bash
make -j 4
make install
```
<br>

## Ubuntu Linux
[Ubuntu 14.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#ubuntu-14xx) |
[Ubuntu 16.xx/17.xx/18.xx](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#ubuntu-16.xx/17.xx/18.xx)

### Ubuntu 14.xx
These instructions have been tested on Ubuntu 14.04 LTS (Trusty Tahr).

#### You first need to install some prerequisite packages:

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

#### Then, grab the cockatrice source code and create a directory to host the build:

```bash
# Get a copy of Cockatrice's source code
git clone git://github.com/Cockatrice/Cockatrice
# Create a directory to host the build process
cd Cockatrice
mkdir build
cd build
```

#### Now, configure the build and create a deb package

```bash
# Configure the build
cmake .. -DWITH_SERVER=1
# Alternatively, if you want to create a debug build to troubleshoot issues:
# cmake .. -DWITH_SERVER=1 -DCMAKE_BUILD_TYPE=Debug

# Compile Cockatrice and build a debian package
make package
```

#### At last, install the package.

```bash
# Install the package
sudo dpkg -i Cockatrice*.deb
```

>Currently the appmenu-qt5 package is broken in Ubuntu 14.xx (https://bugs.launchpad.net/appmenu-qt5/+bug/1380702),
>so you may want to remove it in order to get working hotkeys.
>```bash
>sudo apt-get remove appmenu-qt5
>```

### Ubuntu 16.xx/17.xx/18.xx

These instructions have been tested on:
* 16.04 LTS (Xenial Xerus)
* 17.10 (Artful Aardvark)
* 18.04 LTS (Bionic Beaver)

These versions of Ubuntu are recent enough to provide up-to-date dependencies,
so you won't need to add any external repository. Just ensure you installed
all the prerequisite packages:

#### You first need to install some prerequisite packages:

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

#### Then, grab the cockatrice source code and create a directory to host the build:

```bash
# Get a copy of Cockatrice's source code
git clone git://github.com/Cockatrice/Cockatrice
# Create a directory to host the build process
cd Cockatrice
mkdir build
cd build
```

#### Now, configure the build and create a deb package

```bash
# Configure the build
cmake .. -DWITH_SERVER=1
# Alternatively, if you want to create a debug build to troubleshoot issues:
# cmake .. -DWITH_SERVER=1 -DCMAKE_BUILD_TYPE=Debug

# Compile Cockatrice and build a debian package
make package
```

#### At last, install the package.
```bash
# Install the package
sudo dpkg -i Cockatrice*.deb
```

#### Alternatively, you can install Cockatrice directly
```bash
sudo make install
```

>As with Ubuntu 14, hotkeys don't work by default, so you'll probably want to disable the menu integration in order to >enable them.
>```bash
>sudo apt-get remove appmenu-qt5
>```


## Raspberry Pi

In order to install Cockatrice (or Servatrice) on the Raspberry Pi you will need to be running raspbian stretch. Due to the amount of memory that is required in order to compile the application you will also need to make sure you have at least 2GB of swap space configured.  If you are unfamiliar with how to increase your swap file size on the Raspberry Pi one decent article available is located at http://raspberrypimaker.com/adding-swap-to-the-raspberrypi/ .

#### Install dependencies:

```bash
sudo apt-get install build-essential g++ cmake qt5-default qtbase5-dev-tools libprotobuf-dev protobuf-compiler git libqt5websockets5 libqt5websockets5-dev libmariadb-dev-compat qttools5-dev-tools libqt5svg5-dev qtmultimedia5-dev libqt5sql5-mysql
```

#### Download and build the sources:

```bash
git clone git://github.com/Cockatrice/Cockatrice
cd Cockatrice
mkdir build
cd build
cmake ..
make
sudo make install
```

Once completed, it is recommended to restart your Raspberry Pi.  This will allow for the X Windows manager to shutdown properly and upon restart add the Cockatrice application shortcut to the Games menu.

>NOTE: If you would like to install both cockatrice (client) and servatrice (server) run the command ```cmake -DWITH_SERVER=1 ..``` in place of ```cmake ..```