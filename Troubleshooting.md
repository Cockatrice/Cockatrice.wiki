# How to solve common Cockatrice problems.

## I don't have sounds

Check your settings. Make sure that sounds are enabled. If enabled, check that the sound file location setting is correct. If it's not correct, check for the sound files under Program Files/Cockatrice (on windows).

## I'm missing images for some cards

If you're on a client from 2014, update to a newer version. If you're on a newer version, check your settings and make sure that your picture cache size setting isn't too small. If you have a lot of HQ card images, it might be consuming all the available image cache memory.

## "Failed start because MSVCP100.dll was not found"

Your installation of windows is missing the `vc_redist` package required by Cockatrice.

This can be solved for 32bit installs using the [installer from Microsoft](http://www.microsoft.com/en-us/download/details.aspx?id=5555). More details if needed: [#160](https://github.com/Cockatrice/Cockatrice/issues/160)

## "Application failed to initiate correctly (0xc000001d)"

Your computer processor is missing some instructions needed to run modern software: you should stick with a Cockatrice version built with older libraries, still compatible with your computer's processor.

Technical details: since version 5.3, the Qt libraries used by Cockatrice are compiled by default with [SSE2](http://en.wikipedia.org/wiki/SSE2) support enabled. More details if needed: [#219](https://github.com/Cockatrice/Cockatrice/issues/219)
