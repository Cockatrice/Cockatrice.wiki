[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

<pre>
These images were NOT built by the Cockatrice core developers, and are unsupported.

Use at your own risk!
</pre>


- **Linux**<br>
    - [Debian/Ubuntu](#debianubuntu)<br>
    - [Fedora](#fedora)<br>
    - [Flatpak](#flatpak)<br>
    - [Linuxbrew](#homebrewlinuxbrew)<br>

- **macOS**<br>
    - [Homebrew](#homebrewlinuxbrew)
    - [Homebrew Cask](#homebrew-cask)

---

### Debian/Ubuntu ###

Cockatrice is available as .deb package for the *latest commit to `master` branch*.<br>
Build logs are accessible [here](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds), and the current status of the build server can be checked [here](https://status.tetrarch.co/779771800).<br>
*Hosted and provided by: [skwerlman](https://github.com/skwerlman)*

OS | Release | Debug 
---|---|---
Ubuntu 16.04 LTS | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1604) | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_debug_1604) 
Ubuntu 17.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1710) | N/A 
Debian Stretch | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_stretch) | N/A 


### Fedora ###

*Stable releases* of Cockatrice are available in the [official Fedora repositories](https://apps.fedoraproject.org/packages/cockatrice), hosted by the [Fedora Project](https://getfedora.org/).<br>
*Maintained by: [subpop](https://github.com/subpop)*<br>
<br>
They can be installed either through `dnf` or `GNOME Software`.


### Flatpak ###

Cockatrice is available as .flatpak bundle for *stable releases*, hosted on [Flathub](https://flathub.org/apps/details/io.github.Cockatrice.cockatrice).<br>
*Maintained by: [subpop](https://github.com/subpop) ([Help with keeping it up-to-date!](https://github.com/flathub/io.github.Cockatrice.cockatrice))*<br>
<br>
To install, first get [Flatpak](https://flatpak.org/getting.html) for your distribution and install the Flathub repository:

```
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Then install the `Cockatrice` bundle:

```
$ flatpak install flathub io.github.Cockatrice.cockatrice
```


### Homebrew/Linuxbrew ###

Cockatrice *stable releases* are available as Homebrew and Linuxbrew packages.<br>
*Maintained by: N/A ([Help with maintaining this package!](https://github.com/Homebrew/homebrew-core/blob/master/Formula/cockatrice.rb))*<br>
<br>
To install, you'll need to install [Homebrew](https://brew.sh) or [Linuxbrew](http://linuxbrew.sh/) and then install the `cockatrice` package:

```
$ brew install cockatrice
```


### Homebrew Cask ###

Cockatrice *stable releases* are available as Homebrew Cask binaries.<br>
*Maintained by: N/A ([Help with maintaining this binaries!](https://github.com/Homebrew/homebrew-cask/blob/master/Casks/cockatrice.rb))*<br>
<br>
To install, you'll need to install [Homebrew Cask](https://caskroom.github.io/) and then install the `cockatrice` binary:

```
$ brew cask install cockatrice
```
