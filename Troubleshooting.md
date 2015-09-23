# How to solve common Cockatrice problems?

- [I don't have sounds](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#i-dont-have-sounds)
- [I'm missing images for some cards](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#im-missing-images-for-some-cards)
- ["Failed start because MSVCP100.dll was not found"](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#failed-start-because-msvcp100dll-was-not-found)
- ["Failed start because MSVCP120.dll was not found"](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#failed-start-because-msvcp120dll-was-not-found)
- ["Application failed to initiate correctly (0xc000001d)"](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#application-failed-to-initiate-correctly-0xc000001d)

## I don't have sounds

Check your settings. Make sure that sounds are enabled. If enabled, check that the sound file location setting is correct. If it's not correct, check for the sound files under Program Files/Cockatrice (on windows).

## I'm missing images for some cards

Check out [the FAQ wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#some-of-my-cards-dont-have-art) for more info.

## "Failed start because MSVCP100.dll was not found"

Your installation of windows is missing the Visual C++ runtime libraries (32bit) required by Cockatrice.

This can be solved by using the [x86 installer from Microsoft (MSVC2010)](http://www.microsoft.com/en-us/download/details.aspx?id=5555). 

## "Failed start because MSVCP120.dll was not found"

### On Windows 10

Run Windows Update and make sure everything is up to date. Microsoft doesn't currently offer a downloadable installer for this.

### On other Windows

Your installation of windows is missing the Visual C++ runtime libraries (32bit) required by Cockatrice.

This can be solved by using the [x86 installer from Microsoft (MSVC2013)](https://www.microsoft.com/en-us/download/details.aspx?id=40784). 


## "Application failed to initiate correctly (0xc000001d)"

Your computer processor is missing some instructions needed to run modern software: you should stick with a Cockatrice version built with older libraries, still compatible with your computer's processor.

Technical details: since version 5.3, the Qt libraries used by Cockatrice are compiled by default with [SSE2](http://en.wikipedia.org/wiki/SSE2) support enabled. More details if needed: [#219](https://github.com/Cockatrice/Cockatrice/issues/219)

The last known good build of the windows client that supports this type of older processor can be located at: http://www.woogerworks.com/files/cockatrice_weeklybuilds/Cockatrice-WindowsClient_Qt4_0d5e169.exe
