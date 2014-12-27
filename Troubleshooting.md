# How to solve common Cockatrice problems.

## "Failed start because MSVCP100.dll was not found"

Your installation of windows is missing the `vc_redist` package required by Cockatrice.

This can be solved for 32bit installs using the [installer from Microsoft](http://www.microsoft.com/en-us/download/details.aspx?id=5555). More details if needed: [#160](https://github.com/Cockatrice/Cockatrice/issues/160)

## "Application failed to initiate correctly (0xc000001d)"

Your computer processor is missing some instructions needed to run modern software: you should stick with a Cockatrice version built with older libraries, still compatible with your computer's processor.

Technical details: since version 5.3, the Qt libraries used by Cockatrice are compiled by default with [SSE2](http://en.wikipedia.org/wiki/SSE2) support enabled. More details if needed: [#219](https://github.com/Cockatrice/Cockatrice/issues/219)

## I don't have sounds using the Summer Magic client release.

There's a bug in the installer. Sounds can be enabled by changing your settings to point to the install location (Inside Program Files\Cockatrice on windows)

## I don't see images for things like basic lands in the Summer Magic release
There is a known bug with the image downloading routines in Summer magic that if your sets list contains a set that does not have multiverse ID's for the cards in it, that when the cards with no MUID is reached it causes all images after that image to fail to download untill the client is restarted. To resolve this, go to edit sets (**`Deck Editor -> Card Database -> Edit Sets`**) and move the sets **`ATH, DKM, DPA, HHO, ITP, and RQS`** to the very bottom. If you're on the latest build of Cockatrice (Aug 8, 2014 or newer) go to **`Cockatrice -> Settings -> "Reset/Clear Downloaded Pictures"`** to clear your pictures. If not, manually delete the contents of your `downloadedPics` folder. Afterwards, restart your client.

## I just downloaded the most recent client and updated my card database using oracle and it seems that half my card images dont exist
There is a known issue with the promotional card set images.  We do not recommend that you select them during the "set selection" screen when using the oracle tool but if you have to resolve this, go to edit sets (**`Deck Editor -> Card Database -> Edit Sets`**) and move the sets containing the lower case p followed by the set abbreviation to the very bottom (example pFNM). If you're on the latest build of Cockatrice (Aug 8, 2014 or newer) go to **`Cockatrice -> Settings -> "Reset/Clear Downloaded Pictures"`** to clear your pictures. If not, manually delete the contents of your `downloadedPics` folder. Afterwards, restart your client.  We strongly encourage that you re-run the oracle tool and not choose the promotional sets.