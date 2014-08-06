## On Windows


**Compiling with Visual C++ 2010**

To build Cockatrice, we need the Cockatrice source code, its dependencies and build
tools of course. Everything is freely available. 

**Prerequisites**

1. Microsoft Windows SDK for Windows 7
2. Visual C++ 2010 SP 1 Compiler Update for Windows SDK 7.1 
3. Microsoft Visual C++ 2010 Express 
4. Microsoft Visual Studio 2010 Service Pack 1 
5. Qt libraries 
6. CMake 
7. Git 
8. Protobuf 
9. Nullsoft Scriptable Install System 

**Download location of the Prerequisites**

1. http://www.microsoft.com/en-us/download/details.aspx?id=8279
2. http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=4422
3. http://go.microsoft.com/?linkid=9709949
4. http://www.microsoft.com/en-us/download/details.aspx?id=23691
5. http://download.qt-project.org/official_releases/qt/4.8/4.8.6/qt-opensource-windows-x86-vs2010-4.8.6.exe
6. http://www.cmake.org/files/v2.8/cmake-2.8.12.2-win32-x86.exe
7. http://git-scm.com/download/win
8. http://protobuf.googlecode.com/files/protobuf-2.5.0.zip
9. http://nsis.sourceforge.net/Download

**Installation of the Prerequisites**

Problems will occur if you don’t install the first four steps (all the Microsoft SDK and Visual Studio packages) in the exact order listed here.

1. Install Microsoft Windows SDK for Windows 7.
2. Apply the Visual C++ 2010 SP 1 Compiler Update for Windows SDK 7.1
3. Install Visual C++ 2010 Express (Start the web installer, you may disable Silverlight)
4. Apply Visual C++ 2010 Express Service Pack 1
5. Install Qt libraries.
6. Install NSIS.
7. Install cmake. (Choose to add CMake to the System path.)
8. Install git. (Choose Run Git from Windows Command Prompt.)

**Compile from source**

TODO - See [the user manual pdf](https://github.com/Daenyth/Cockatrice/blob/master/doc/usermanual/Usermanual.pdf) 
_See page #9._

## On OS X
You can compile cockatrice manually following the instructions in the [README](https://github.com/Daenyth/Cockatrice/blob/master/README.md) after installing the dependencies.

#### Compiling with Homebrew
Install compile dependencies, run `brew install qt cmake protobuf`.

If you are compiling servatrice, also install `libgcrypt`.

#### Compiling with Macports
Macports has an unofficially-submitted cockatrice portfile in the native tree, and you can simply `sudo port install cockatrice`. Any issues should be directed to the macports maintainer before being raised here.

Note: For troubleshooting failed port installs due to Qt4 on OSX 10.6, check [#132](https://github.com/Daenyth/Cockatrice/issues/132)

For manual compiling, install dependencies `sudo port install qt4-mac protobuf-cpp cmake`.

For servatrice, you also need to install `libgcrypt`.

## On Linux
### Ubuntu
You can compile cockatrice manually following the instructions in the [README](https://github.com/Daenyth/Cockatrice/blob/master/README.md) after installing the dependencies.

Install dependencies with `sudo apt-get install qtmobility-dev libprotobuf-dev protobuf-compiler libqt4-dev`

### Arch Linux
Cockatrice is available in the AUR as [cockatrice-git](https://aur.archlinux.org/packages/cockatrice-git/)