## Read this first!
These images were not built by the Cockatrice core developers, and are unsupported. **Use at your own risk.**

## Unofficial Builds

Provided by [skwerlman](https://github.com/skwerlman). Build logs are accessible [here](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds).

OS | Release | Debug 
---|---|---
Ubuntu 16.04 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1604) | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_debug_1604) 
Ubuntu 16.10 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_1610) | N/A 
Debian Stretch | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_stretch) | N/A 
Fedora 22 | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_rc_fedora22) | [Download](https://gitlab.tetrarch.co/cockatrice/cockatrice/builds/artifacts/master/download?job=build_debug_fedora22) 

## Unofficial Flatpak

Provided by [subpop](https://github.com/subpop).

Install flatpak [as per your distribution](http://flatpak.org/getting.html). Then install cockatrice:

```
flatpak install --from http://subpopculture.s3-website-us-west-1.amazonaws.com/cockatrice.flatpakref
```

Many desktop environments integrate the .desktop files provided by flatpak packages, so you should be able to find "Cockatrice" in your menu (GNOME Applications in the Overview, for example).

You can also run the flatpak via `run`:

```
flatpak run io.github.Cockatrice
```