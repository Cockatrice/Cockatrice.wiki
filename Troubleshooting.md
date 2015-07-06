# How to solve common Cockatrice problems?

- [I don't have sounds](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#i-dont-have-sounds)
- [I'm missing images for some cards](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#im-missing-images-for-some-cards)
- ["Failed start because MSVCP100.dll was not found"](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#failed-start-because-msvcp100dll-was-not-found)
- ["Failed start because MSVCP120.dll was not found"](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#failed-start-because-msvcp100dll-was-not-found)
- ["Application failed to initiate correctly (0xc000001d)"](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#application-failed-to-initiate-correctly-0xc000001d)

## I don't have sounds

Check your settings. Make sure that sounds are enabled. If enabled, check that the sound file location setting is correct. If it's not correct, check for the sound files under Program Files/Cockatrice (on windows).

## I'm missing images for some cards

If you're on a client from 2014, update to a newer version. If you're on a newer version, check your settings and make sure that your picture cache size setting isn't too small. If you have a lot of HQ card images, it might be consuming all the available image cache memory.

## "Failed start because MSVCP100.dll was not found"

Your installation of windows is missing the Visual C++ runtime libraries (32bit) required by Cockatrice.

This can be solved by using the [x86 installer from Microsoft](http://www.microsoft.com/en-us/download/details.aspx?id=5555). 

## "Failed start because MSVCP120.dll was not found"

Your installation of windows is missing the Visual C++ runtime libraries (32bit) required by Cockatrice.

This can be solved by using the [x86 installer from Microsoft](https://www.microsoft.com/en-us/download/details.aspx?id=40784). 


## "Application failed to initiate correctly (0xc000001d)"

Your computer processor is missing some instructions needed to run modern software: you should stick with a Cockatrice version built with older libraries, still compatible with your computer's processor.

Technical details: since version 5.3, the Qt libraries used by Cockatrice are compiled by default with [SSE2](http://en.wikipedia.org/wiki/SSE2) support enabled. More details if needed: [#219](https://github.com/Cockatrice/Cockatrice/issues/219)
