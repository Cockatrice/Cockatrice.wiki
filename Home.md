# Installing Cockatrice

## On Windows
TODO - See [the user manual pdf](https://github.com/Daenyth/Cockatrice/blob/master/doc/usermanual/Usermanual.pdf)

## On OS X
You can compile cockatrice manually following the instructions in the [README](https://github.com/Daenyth/Cockatrice/blob/master/README.md) after installing the dependencies.

#### Compiling with Homebrew
Install compile dependencies, run `brew install qt cmake protobuf`.

If you are compiling servatrice, also install `libgcrypt`.

#### Compiling with Macports
Macports has cockatrice present officially, and you can simply `sudo port install cockatrice`.

For manual compiling, install dependencies `sudo port install qt4-mac protobuf-cpp cmake`.

For servatrice, you also need to install `libgcrypt`.

## On Linux
### Ubuntu
You can compile cockatrice manually following the instructions in the [README](https://github.com/Daenyth/Cockatrice/blob/master/README.md) after installing the dependencies.

Install dependencies with `sudo apt-get install qtmobility-dev libprotobuf-dev protobuf-compiler libqt4-dev`

### Arch Linux
Cockatrice is available in the AUR as [cockatrice-git](https://aur.archlinux.org/packages/cockatrice-git/)