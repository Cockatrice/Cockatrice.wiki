[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

<br><pre>
These images were NOT built by the Cockatrice core developers, and are unsupported.<br>

They might be outdated, too. Use at your own risk!
For comparison, check the newest releases here: [Official Releases](https://github.com/Cockatrice/Cockatrice/releases)
</pre>


- **Linux**<br>
    - [Arch](#Arch)<br>
    - [Debian/Ubuntu](#debianubuntu)<br>
    - [Fedora](#fedora)<br>
    - [Flatpak](#flatpak)<br>
    - [Homebrew Cask on Linux](#homebrew-cask-linux)<br>

- **macOS**<br>
    - [Homebrew Cask](#homebrew-cask-macos)

<br>

---

<br>

## Arch ##

*Stable releases* of Cockatrice are available in the [official AUR (Arch user repositories)](https://aur.archlinux.org/packages/cockatrice-client-git/).<br>
*Maintained by: [FFY00](https://github.com/FFY00)*<br>

(There is also a [community package](https://www.archlinux.org/packages/community/x86_64/cockatrice/) from the same maintainer)

<br>

## Debian/Ubuntu ##

Cockatrice is available as .deb package for the *latest commit to `master` branch*.<br>
Build logs are accessible [here](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds), and the current status of the build server can be checked [here](https://status.tetrarch.co/779771800).<br>
*Hosted and provided by: [skwerlman](https://github.com/skwerlman)*

OS | Release | Debug 
---|---|---
Ubuntu 16.04 LTS | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1604) | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_debug_1604) 
Ubuntu 17.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1710) | N/A 
Debian Stretch | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_stretch) | N/A 

<br>

## Fedora ##

*Stable releases* of Cockatrice are available in the [official Fedora repositories](https://apps.fedoraproject.org/packages/cockatrice), hosted by the [Fedora Project](https://getfedora.org/).<br>
*Maintained by: [subpop](https://github.com/subpop)*<br>
<br>
They can be installed either through `dnf` or `GNOME Software`.

<br>

## Flatpak ##

Cockatrice is available as .flatpak bundle for *stable releases*, hosted on [Flathub](https://flathub.org/apps/details/io.github.Cockatrice.cockatrice).<br>
*Maintained by: [subpop](https://github.com/subpop) ([Help with keeping it up-to-date!](https://github.com/flathub/io.github.Cockatrice.cockatrice#readme))*<br>
<br>
<a href='https://flathub.org/apps/details/io.github.Cockatrice.cockatrice'><img width='240' alt='Download Cockatrice on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.svg'/></a>

>Flatpak is already included in recent versions of `Endless OS` and `Linux Mint` for example!

To use [flatpak](https://flatpak.org), first [get setup for your distribution](https://flatpak.org/setup) and add the flathub repository:
```
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Then install the `Cockatrice` bundle:
```
$ flatpak install flathub io.github.Cockatrice.cockatrice
```

<br>

## Homebrew Cask (Linux) ##

To use Homebrew Cask on Linux, you have to install Homebrew first. (→ [Setup instructions](https://docs.brew.sh/Homebrew-on-Linux))<br>

Then read the second part of the [Homebrew Cask](#homebrew-cask-macos) section below for the Cockatrice installation.

<br>

---

<br>

## Homebrew Cask (macOS) ##

Cockatrice *stable releases* are available as Homebrew Cask binaries.<br>
*Maintained by: N/A ([Help with maintaining this binaries!](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/cockatrice.rb))*<br>
<br>

>1. To use Homebrew Cask, you have to install [Homebrew](https://brew.sh) first:
>```
>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
>```

>2. Then install the `cockatrice` binary:
>```
>$ brew cask install cockatrice
>```

<br>