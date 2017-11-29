[&nbsp; &larr; Back to Compiling Overview](/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice)

<pre>
These images were not built by the Cockatrice core developers, and are unsupported.

Use at your own risk!
</pre>

### Debian/Ubuntu Linux Packages ###

Provided by [skwerlman](https://github.com/skwerlman).
Build logs are accessible [here](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds).

OS | Release | Debug 
---|---|---
Ubuntu 16.04 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1604) | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_debug_1604) 
Ubuntu 16.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1610) | N/A 
Ubuntu 17.04 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1704) | N/A 
Ubuntu 17.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1710) | N/A 
Debian Stretch | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_stretch) | N/A 

### Fedora Linux Packages ###

Fedora 24 and up include Cockatrice packages in their [official repositories](https://apps.fedoraproject.org/packages/cockatrice) (maintained by [subpop](https://github.com/subpop)).<br>
They can be installed either through `dnf` or `GNOME Software`.

### Flatpak ###

Cockatrice is now also available as a Flatpak bundle, hosted by [Flathub](https://flathub.org) (maintained by [subpop](https://github.com/subpop)).<br>
To install, first [get Flatpak for your distro](http://flatpak.org/getting.html) and install the Flathub repository:

```
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Then install `io.github.Cockatrice.cockatrice`:

```
$ flatpak install flathub io.github.Cockatrice.cockatrice
```