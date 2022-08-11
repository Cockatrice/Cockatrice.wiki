[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

<br>

<pre>
These images were not built by the Cockatrice core developers, and are not supported directly.<br>
They might be outdated, compare their version with our recent <a href="https://github.com/Cockatrice/Cockatrice/releases">Official Releases</a>.</pre>

- **Linux**
    - [Arch Linux](#arch-linux)
    - [Fedora](#Fedora)
    - [Flatpak](#flatpak)
    - [Homebrew Cask on Linux](#homebrew-cask-linux)
    - [Solus](#Solus)

- **BSD**
    - [FreeBSD](#FreeBSD)

- **macOS**
    - [Homebrew Cask](#homebrew-cask-macos)

<br>

---

<br>

## Arch Linux

- **Stable releases** of Cockatrice are available in [community](https://www.archlinux.org/packages/community/x86_64/cockatrice/).<br>
*Maintained by: [FFY00](https://github.com/FFY00)*<br>

    Install through pacman using:
    ```
    # pacman -S cockatrice
    ```

- **Cutting edge** versions are also available through the Aur for the [server](https://aur.archlinux.org/packages/cockatrice-server-git/) and the [client](https://aur.archlinux.org/packages/cockatrice-client-git/).<br>
*Maintained by: [Skwerlman](https://tetrarch.co)*

<br>

## Fedora

Fedora includes Cockatrice packages in its [official repositories](https://packages.fedoraproject.org/pkgs/cockatrice/cockatrice/).<br>
*Maintained by linkdupont.*

They can be installed either through `dnf` or `GNOME Software`.

<br>

## Flatpak

Cockatrice is available as .flatpak bundle for *stable releases*, hosted on [Flathub](https://flathub.org/apps/details/io.github.Cockatrice.cockatrice).<br>
*Maintained by: [subpop](https://github.com/subpop) ([Help with keeping it up-to-date!](https://github.com/flathub/io.github.Cockatrice.cockatrice#readme))*<br>
<br>
<a href='https://flathub.org/apps/details/io.github.Cockatrice.cockatrice'><img width='240' alt='Download Cockatrice on Flathub' src='https://flathub.org/assets/badges/flathub-badge-en.svg'/></a>

To use [flatpak](https://flatpak.org), first [get setup for your distribution](https://flatpak.org/setup) and make sure the flathub repository is enabled.

Then install the `Cockatrice` bundle:
```
$ flatpak install flathub io.github.Cockatrice.cockatrice
```

<br>

## Homebrew Cask (Linux)

To use Homebrew Cask on Linux, you have to install Homebrew first. (→ [Setup instructions](https://docs.brew.sh/Homebrew-on-Linux))<br>

You can then use the brew command to install:
```
$ brew cask install cockatrice
```

<br>

## Solus
Cockatrice is packaged in [Solus' repositories](https://dev.getsol.us/source/cockatrice/).<br>
*Maintained by: ??*

<br>

---

<br>

## FreeBSD
Cockatrice is available through [FreeBSD ports](https://cgit.freebsd.org/ports/tree/games/cockatrice).<br>
*Maintained by: [Sean Bruno](https://people.freebsd.org/~sbruno/)*<br>

<br>

---

<br>

## Homebrew Cask (macOS)

Cockatrice *stable releases* are available as Homebrew Cask binaries ([Homebrew Formulae page](https://formulae.brew.sh/cask/cockatrice)).<br>
*Maintained by: Homebrew contributors ([Help with maintaining these binaries!](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/cockatrice.rb))*<br>

>1. To use Homebrew Cask, you have to install [Homebrew](https://brew.sh) first:
>```
>/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
>```

>2. Then install the `cockatrice` binary:
>```
>$ brew cask install cockatrice
>```

<br>
