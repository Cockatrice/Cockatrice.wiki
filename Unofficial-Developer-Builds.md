<pre>
These images were not built by the Cockatrice core developers, and are unsupported.

Use at your own risk!
</pre>

## Debian/Ubuntu Linux Packages ##

Cockatrice is available as .deb package for the *latest commit to `master` branch*.<br>
Build logs are accessible [here](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds).<br>
*Hosted and provided by: [skwerlman](https://github.com/skwerlman)*

> At the moment (Jan 18, 2018), builds for 16.10 and 17.04 are failing for an unknown reason (possibly a Canonical infrastructure issue?), so these packages are slightly out of date. Other builds are unaffected.

OS | Release | Debug 
---|---|---
Ubuntu 16.04 LTS | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1604) | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_debug_1604) 
Ubuntu 16.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1610) | N/A 
Ubuntu 17.04 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1704) | N/A 
Ubuntu 17.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1710) | N/A 
Debian Stretch | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_stretch) | N/A 


## Fedora Linux Packages ##

Recent Fedora versions include *stable releases* of Cockatrice in their [official repositories](https://apps.fedoraproject.org/packages/cockatrice).<br>
*Maintained by: [subpop](https://github.com/subpop)*<br>
<br>
They can be installed either through `dnf` or `GNOME Software`.


## Flatpak ##

Cockatrice is available as Flatpak bundle for *stable releases*, hosted by [Flathub](https://flathub.org).<br>
*Maintained by: [subpop](https://github.com/subpop) ([easily help with keeping it up-to-date!](https://github.com/flathub/io.github.Cockatrice.cockatrice))*<br>
<br>
To install, first [get Flatpak for your distro](http://flatpak.org/getting.html) and install the Flathub repository:

```
$ flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

Then install `io.github.Cockatrice.cockatrice`:

```
$ flatpak install flathub io.github.Cockatrice.cockatrice
```