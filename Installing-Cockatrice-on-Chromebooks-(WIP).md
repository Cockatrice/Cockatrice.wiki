## A note on installing from source
There are several ways to install Cockatrice on a Chromebook. This article will focus on installing it using Flatpak. To install Cockatrice from source instead, follow the steps to enable Linux apps, and then follow the [Debian Buster compilation guide](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice-(Linux)#debian-instructions).

## Enabling Linux Apps

These steps may change! If they do not work for you, you can find the official instructions [here](https://support.google.com/chromebook/answer/9145439).

1. Open [chrome://settings](chrome://settings) in your browser
2. Scroll down to **Linux (Beta)**
3. Enable it, and follow the on-screen instructions. This can take some time.

## Setting Up Flatpak

1. Open the Launcher, and select Terminal
2. Update your Linux environment:
    - `sudo apt update && sudo apt upgrade`
3. Install Flatpak
    - `sudo apt install flatpak`
4. Enable the Flathub repository
    - `flatpak --user remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo`
5. Fetch updated repo information
    - `flatpak update`

## Installing and launching Cockatrice

1. Install the Cockatrice flatpak
    - `flatpak --user install io.github.Cockatrice.cockatrice`
2. Open the Launcher, and select Cockatrice


## Updating Cockatrice

Cockatrice can be updated with `flatpak update`