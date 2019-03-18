[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

> **TODO:** <br>
> Instructions miss xz support (oracle)<br>
> Instructions are for compiling a 32bit version only

# Compiling On Windows

The windows compiling instructions have been tested successfully using a Windows 7 SP1 and Windows 10 computer when using Visual Studio 2017 community editions.

## Required Software
01. [Visual Studio 2017 Community Edition](https://go.microsoft.com/?linkid=9832280)

    > Workloads
    >    &rarr; Desktop development with C++ &rarr; Check all boxes under summary section (right side of window)

02. [Qt libraries](https://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe)

    > You only need to install **Qt &rarr; Qt5.7 &rarr; msvc2015 32-bit**

03. [CMake](https://cmake.org/files/v3.9/cmake-3.9.0-win32-x86.msi) 

    > Choose to add CMake to the System path for all users.

04. [Git for Windows](https://github.com/git-for-windows/git/releases/download/v2.13.3.windows.1/Git-2.13.3-32-bit.exe)

    > During installation select the defaults with the exception of<br>
    > **Use Git from Git Bash only &rarr; Use Git from the Windows Command Prompt**<br>
    > **Use MinTTY &rarr; Use Windows default console window**

05. [Nullsoft Scriptable Install System ](https://prdownloads.sourceforge.net/nsis/nsis-3.0b1-setup.exe?download)
06. [GnuWin zLib](http://gnuwin32.sourceforge.net/downlinks/zlib.php)

    > **[There's an known bug in the gnuwin32's zlib package](https://sourceforge.net/p/gnuwin32/bugs/169/)**<br>
    > To resolve edit `C:\program files (x86)\GnuWin32\include\zconf.h` with admin rights.<br>
    > At line #287 and change `#if 1` to `#ifdef HAVE_UNISTD_H`

07. [OpenSSL for Windows 1.0.2r](https://slproweb.com/products/Win32OpenSSL.html)

    > Win32 Open-SSL (**NOT** Light version)<br>
    > Use version 1.0.2r.  Avoid version 1.1.x as it is [not compatible with Qt right now](https://bugreports.qt.io/browse/QTBUG-52905)

08. [MySql Database Server](https://dev.mysql.com/get/Downloads/MySQLInstaller/mysql-installer-web-community-5.7.21.0.msi)
    
09. [Powershell Version 4.0](http://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx)

    > If you are on Windows 7 or 8, you will need to do this step<br>
    > Windows 8.1 and 10 have Powershell Version 4.0 built in

## Compiling Protobuf
As protobuf provides neither an installer nor the libraries needed for Cockatrice, you have to build those with Visual Studio from the protobuf sources.

1. Open a Git CMD
2. Execute the following commands from inside the shell window:<br>
        
        git clone https://github.com/google/protobuf C:\protobuf
        cd C:\protobuf\cmake
        mkdir build
        cd build
        cmake -G "Visual Studio 15 2017" -Dprotobuf_MSVC_STATIC_RUNTIME=0 -DCMAKE_INSTALL_PREFIX=../../../install -Dprotobuf_BUILD_TESTS=OFF ..

3. Open Visual Studio and open the protobuf.sln project located under C:\protobuf\cmake\build
4. Choose **"Release"** in the Solutions Configurations drop down along the top toolbar. Failure to do so will result in build errors.
5. Right click and choose build for the following projects in the solutions explorer along the right.

        libprotobuf, libprotobuf-lite, libprotoc, protoc


## Compiling Cockatrice
01. Open Git CMD
02. Execute the following commands from inside the shell window:

```bat
$ git clone https://github.com/Cockatrice/Cockatrice C:\Cockatrice
$ mkdir C:\Cockatrice\build
$ cd C:\Cockatrice\build
$ cmake .. -DCMAKE_PREFIX_PATH="C:\Qt\5.7\msvc2015\lib\cmake;C:\protobuf\src;C:\protobuf\cmake\build\Release" -DWITH_SERVER=1
```
03. Open VS2017 and open the Cockatrice.sln project (C:\Cockatrice\build)
04. Choose "Release" in the Solutions Configurations drop down along the top toolbar.
05. Right click and choose build for the following projects in the solutions explorer along the right.

        PACKAGE

If all goes well, each should compile successfully. Once completed there will be an executable installer file located under the `C:\Cockatrice\build` directory.

## Configuring Build Environment to run application from with-in Visual Studios

01. Open VS2017 and open the Cockatrice.sln project (C:\Cockatrice\build)
02. Choose "Release" in the Solutions Configurations drop down along the top toolbar.
03. Right click and choose build for the following projects in the solutions explorer along the right.

        INSTALL

If all goes well, each should compile successfully.  Once completed there will be a folder under `C:\Cockatrice\build` directory named `Release` that contains all the files needed to execute the application.

04. Open windows file explorer and select all the files under the `Release` folder described in step 03.
05. Copy the selected files to `C:\Cockatrice\build\cockatrice\Release` folder choose to "skip" any files that are trying to be overwritten.
06. Copy the selected files to `C:\Cockatrice\build\oracle\Release` folder choose to "skip" any files that are trying to be overwritten.
07. Copy the selected files to `C:\Cockatrice\build\servatrice\Release` folder choose to "skip" any files that are trying to be overwritten.

You should now be able to open the Cockatrice project in Visual Studio, right click on any of the 3 project solutions (cockatrice, oracle, or servatrice) and choose Debug &rarr; Start new instance and the application will now start from with-in Visual Studio allowing you to see various statistics and outputs.
