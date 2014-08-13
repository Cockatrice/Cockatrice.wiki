# How to solve common Cockatrice problems.

## "Failed start because MSVCP100.dll was not found"

Your installation of windows is missing the `vc_redist` package required by Cockatrice.

This can be solved for 32bit installs using the [installer from Microsoft](http://www.microsoft.com/en-us/download/details.aspx?id=5555). More details if needed: [#160](https://github.com/Daenyth/Cockatrice/issues/160)

## I don't have sounds using the Summer Magic client release.

There's a bug in the installer. Sounds can be enabled by changing your settings to point to the install location (Inside Program Files\Cockatrice on windows)

## I don't see images for things like basic lands in the Summer Magic release
There is a known bug with the image downloading routines in Summer magic that if your sets list contains a set that does not have multiverse ID's for the cards in it, that when the cards with no MUID is reached it causes all images after that image to fail to download till the client is restarted. To resolve this, make sure the sets **DKM, HHO, ATH, ITP, DKM, RQS, and DPA** are all moved to the very bottom of your order **(Deck Editor -> Card Database -> Edit Sets)**. Next, close your cockatrice client and delete the contents of your pictures directory folder.  Restart your client and attempt to click on one of the previously missing images.