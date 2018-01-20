[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

# Compiling On Windows

The windows compiling instructions have been tested successfully using a Windows 7 SP1 and Windows 10 computer when using Visual Studio 2015 and 2017 community editions.

## Required Software
01. [Visual Studio 2017](https://go.microsoft.com/?linkid=9832280)

<details><summary>When installing, you need to select the following options</summary>

```
Visual Studio Community Edition
    -> Workloads
        -> Desktop development with C++
        -> Check all boxes under summary section (right side of window)

    -> Individual components
        (.NET)
        -> .NET Framework 4.6.1 SDK
        -> .NET Framework 4.6.1 targeting pack
        (Code tools)
        -> Git for Windows
        -> GitHub extension for Visual Studio
        -> Static analysis tools
        -> Text Template Transformation
        (Compilers, build tools, and runtimes)
        -> C# and Visual Basic Roslyn compilers
        -> C++/CLI support
        -> Clang/C2 (experimental)
        -> IncrediBuild
        -> MSBuild
        -> Standard Library Modules
        -> VC++ 2015.3 v140 toolset (x86_64)
        -> VC++ 2017 v141 toolset (x86_64)
        -> Visual C++ Tools for CMake
        -> Windows Universal CRT SDK
        -> Windows XP support for C++
        (Debugging and testing
        -> C++ profiling tools
        -> Just-In-Time debugger
        (Development activities)
        -> Visual Studio C++ core features
        (Games and Graphics)
        -> Grpahics debugger and GPU profiler for DirectX
        (SDKs, libraries and frameworks)
        -> Graphics Tools Windows 8.1 SDK
        -> MFC and ATL support (x86 and x64)
        -> Visual C++ ATL support
        -> Windows 10 SDK (10.0.10240.0)
        -> Windows 10 SDK (10.0.10586.0)
        -> Windows 10 SDK (10.0.14393.0)
        -> Windows 10 SDK (10.0.15063.0) for Desktop C++ x86 and x64)
        -> Windows 8.1 SDK
``` 
</details>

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

07. [OpenSSL for Windows 1.0.2n](https://slproweb.com/download/Win32OpenSSL-1_0_2n.exe)

    > Win32 Open-SSL (**NOT** Light version)<br>
    > Avoid version 1.1.x as it is [not compatible with Qt right now](https://bugreports.qt.io/browse/QTBUG-52905)

08. [Mysql Database Server (optional)](https://dev.mysql.com/downloads/mysql/)
    > This is only needed if you want to run Servatrice<br>
    > **Install the x86 version *NOT* the x64 version**<br>
    > [Direct Link](https://dev.mysql.com/get/Downloads/MySQLInstaller/mysql-installer-web-community-5.7.21.0.msi)

09. [Powershell Version 4.0](http://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx)

    > If you are on Windows 7 or 8, you will need to do this step<br>
    > Windows 8.1 and 10 have Powershell Version 4.0 built in

## Compiling Protobuf
As protobuf provides neither an installer nor the libraries needed for Cockatrice, you have to build those with Visual Studio from the protobuf sources.

1. Open a Git Shell
2. Execute the following commands from inside the shell window:<br>
        
        git clone -b v2.6.1 https://github.com/google/protobuf C:\protobuf

3. Open Visual Studio and open the protobuf.sln project located under C:\protobuf\vsprojects
* Upon first opening the solution file you will be prompted to perform a one way conversion. Click ok to begin the conversion and once completed you can close the migration report open in a web browser.

4. View the code to the hash header (libprotobuf &rarr; Header Files &rarr; hash.h) file and add the following line to the top of the file.<br>
        
        #define _SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS 1

5. Choose **"Release"** in the Solutions Configurations drop down along the top toolbar. Failure to do so will result in build errors.
6. Right click and choose build for the following projects in the solutions explorer along the right.

        libprotobuf, libprotobuf-lite, libprotoc, protoc


## Compiling Cockatrice
01. Open Git Shell
02. Execute the following commands from inside the shell window:

```bat
$ git clone https://github.com/Cockatrice/Cockatrice C:\Cockatrice
$ mkdir C:\Cockatrice\build
$ cd C:\Cockatrice\build
$ cmake .. -DCMAKE_PREFIX_PATH="C:\Qt\5.7\msvc2015\lib\cmake;C:\protobuf\src;C:\protobuf\vsprojects\Release"
```
03. Open VS2017 and open the Cockatrice.sln project (C:\Cockatrice\build)
04. Choose "Release" in the Solutions Configurations drop down along the top toolbar.
05. Right click and choose build for the following projects in the solutions explorer along the right.

        PACKAGE

If all goes well, each should compile successfully. Once completed there will be an executable installer file located under the `C:\Cockatrice\build` directory.