[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

# Compiling On Windows

The windows compiling instructions have been tested successfully using a Windows 7 SP1 OR Windows 10 computer when using Visual Studio 2015 community edition.  When using a Visual Studio version other than 2015 you will need to substitute the correct version number in place of apps/commands that contain 2015 in the instructions listed below. Also, Qt only supports Visual Studio 2015 starting at version 5.6.  I believe the command line build instructions below should work for Visual Studio 2013 (Desktop Edition) but has not been tested using that version of Visual Studios.  Building of the client has been tested using Visual Studio 2010, 2013 and 2015 and has been verified to work when using the IDE (GUI) across all editions.

Use [this](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice/e4d3d6217cd3683c0e28ff2adbae792af24a630f#on-windows) guide if you wish to compile from source using the IDE (GUI).

## Required Software
01. [Visual Studio](https://go.microsoft.com/?linkid=9832280)

    > 2015 Community edition is recommended. 
    > When installing, you need to select "Custom" under the type of installation. On the next screen, expand the Programming Languages" section at the top of the features list, and check "Visual C++". It is NOT checked by default. 

02. [Qt libraries](https://download.qt.io/official_releases/online_installers/qt-unified-windows-x86-online.exe)

    > You only need to install Qt->Qt5.7->msvc2015 32-bit

03. [CMake](https://cmake.org/files/v3.6/cmake-3.6.1-win32-x86.zip) 

    > Choose to add CMake to the System path for all users.

04. [GitHub for Windows](https://github.com/git-for-windows/git/releases/download/v2.7.2.windows.1/Git-2.7.2-32-bit.exe)

    > During installation select the defaults with the exception of "Use Git from the Windows Command Prompt" and "Use Windows default console window".

05. [Nullsoft Scriptable Install System ](https://prdownloads.sourceforge.net/nsis/nsis-3.0b1-setup.exe?download)
06. [GnuWin zLib](http://gnuwin32.sourceforge.net/downlinks/zlib.php)

    > There's an known bug in the gnuwin32's zlib package.
    > (https://sourceforge.net/p/gnuwin32/bugs/169/)
    > To resolve edit c:\program files (x86)\GnuWin32\include\zconf.h with admin rights.
    > At line #287 and change `#if 1` to `#ifdef HAVE_UNISTD_H`

07. [OpenSSL for Windows 1.0.2k](http://slproweb.com/products/Win32OpenSSL.html)

    > Win32 Open-SSL (**NOT** Light version)<br>
    > Avoid version 1.1.x as it is not compatible with Qt right now --> [Source](https://bugreports.qt.io/browse/QTBUG-52905)

08. [MariaDB Database Server](https://downloads.mariadb.org/)
    > Only needed for servatrice, install x86 **NOT** x64
    > As of this writing version 10.1.12 of the server has been tested.

09. [Powershell Version 4.0](http://social.technet.microsoft.com/wiki/contents/articles/21016.how-to-install-windows-powershell-4-0.aspx)

    > Windows 7,8,2008R2 & 2012 (8.1,10 & 2012R2 Powershell version 4.0 is built in)

## Compiling Protobuf
As protobuf provides neither an installer nor the libraries needed for Cockatrice, you have to build those with Visual Studio from the protobuf sources.

01. Open the MSBuild Command Prompt for VS2015.

    > On newer versions of windows, click the start button and begin typing "msbuild" and the shortcut to the build prompt should appear.

02. Execute the following commands from inside the shell window:

    > Note:  It may take some time for the upgrade process to complete (2nd command below). 
    > When executing the upgrade command, the command will return instantly however the upgrade is not complete.
    > Please open the task manager and watch for the "Visual Studio" process to complete before continuing. 
    > Also check to make sure `c:\protobuf\vsprojects\libprotobuf.vcxproj` exists before executing the `msbuild` commands.

```bat
"c:\Program Files (x86)\Git\bin\git.exe" clone -b v2.6.1 https://github.com/google/protobuf c:\protobuf
"C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\IDE\devenv.exe" /upgrade c:\protobuf\vsprojects\protobuf.sln

!!! STOP HERE AND VERIFY THE UPGRADE PROCESS COMPLETED SUCCESSFULLY AS NOTED ABOVE BEFORE YOU CONTINUE !!!

copy /Y C:\protobuf\src\google\protobuf\stubs\hash.h C:\protobuf\src\google\protobuf\stubs\hash.tmp
echo #define _SILENCE_STDEXT_HASH_DEPRECATION_WARNINGS 1 > C:\protobuf\src\google\protobuf\stubs\hash.h
type C:\protobuf\src\google\protobuf\stubs\hash.tmp >> C:\protobuf\src\google\protobuf\stubs\hash.h
del /F C:\protobuf\src\google\protobuf\stubs\hash.tmp
msbuild c:\protobuf\vsprojects\libprotobuf.vcxproj /p:Configuration=Release
msbuild c:\protobuf\vsprojects\libprotobuf-lite.vcxproj /p:Configuration=Release
msbuild c:\protobuf\vsprojects\libprotoc.vcxproj /p:Configuration=Release
msbuild c:\protobuf\vsprojects\protoc.vcxproj /p:Configuration=Release
```

If all goes well, each should compile successfully.  You can now close the MSBuild Command Prompt for VS2015.

## Compiling Cockatrice
01. Open the MSBuild Command Prompt for VS2015.

    > On newer versions of windows, click the start button and begin typing "msbuild" and the shortcut to the build prompt should appear.

02. Execute the following commands from inside the shell window:

```bat
"c:\Program Files (x86)\Git\bin\git.exe" clone https://github.com/Cockatrice/Cockatrice c:\Cockatrice
mkdir c:\Cockatrice\build
cd c:\Cockatrice\build
cmake -DWITH_SERVER=1 -DCMAKE_PREFIX_PATH="C:\Qt\5.7\msvc2015\lib\cmake;C:\protobuf\src;C:\protobuf\vsprojects\Release" ..
msbuild C:\Cockatrice\build\PACKAGE.vcxproj /p:Configuration=Release ..
```

If all goes well, each should compile successfully.  Once completed there will be an executable installer file located under the `C:\Cockatrice\build` directory. You can now close the MSBuild Command Prompt for VS2015.