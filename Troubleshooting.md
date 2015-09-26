# How to solve common Cockatrice problems?

- [I don't have sounds](#i-dont-have-sounds)
- [I'm missing images for some cards](#im-missing-images-for-some-cards)
- ["Failed start because MSVCP**100**.dll was not found"](#failed-start-because-msvcp100dll-was-not-found)
- ["Failed start because MSVCP**120**.dll was not found"](#failed-start-because-msvcp120dll-was-not-found)
- [Avast Antivirus is flagging Cockatrice as a potential threat](#avast-antivirus-is-flagging-cockatrice-as-a-potential-threat)
- ["Application failed to initiate correctly (0xc000001d)"](#application-failed-to-initiate-correctly-0xc000001d)
- [I keep getting a "Unknown Error: -1" message upon login]
(https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#unknown-error--1-message-upon-login)
- [I keep getting a "Missing Features" message upon login](https://github.com/Cockatrice/Cockatrice/wiki/Troubleshooting#missing-features-message-upon-login)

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

## Avast Antivirus is flagging Cockatrice as a potential threat

The Oracle tool incorporates the zlib libraries to handle zip files. At some point someone submitted a profile to avast that also included the zlib libraries, and now anything that uses those same libraries will show as infected, because the zlib dlls will be flagged.

## "Application failed to initiate correctly (0xc000001d)"

Your computer processor is missing some instructions needed to run modern software: you should stick with a Cockatrice version built with older libraries, still compatible with your computer's processor.

Technical details: since version 5.3, the Qt libraries used by Cockatrice are compiled by default with [SSE2](http://en.wikipedia.org/wiki/SSE2) support enabled. More details if needed: [#219](https://github.com/Cockatrice/Cockatrice/issues/219)

The last known good build of the windows client that supports this type of older processor can be located at: http://www.woogerworks.com/files/cockatrice_weeklybuilds/Cockatrice-WindowsClient_Qt4_0d5e169.exe


## `Unknown Error: -1` message upon login

The server you are trying to connect with is requiring you to have a newer Cockatrice client, but your client is too old to understand that, and instead displays the `Error: -1` message.

You need to **upgrade your client**.

If you have attempted to install the updated client and still receive this message the install was not completed successfully. Close all clients, backup your deck files, and reboot the PC your on. Remove the current client and verify all the files in the install directory are gone. Finally re-run the new client installer.

## `Missing Features` message upon login

The server you are trying to connect with is requiring a set of features your client does not have.  In order to connect you will need to upgrade your client. To upgrade, download the most recent client.  Close the current client you have and backup your deck files.  Run the installer for the new client and install the client as you did when originally installing the application.