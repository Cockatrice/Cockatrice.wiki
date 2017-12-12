# How to solve common Cockatrice problems?

- [I don't have sounds](#i-dont-have-sounds)
- [I'm missing images for some cards](#im-missing-images-for-some-cards)
- ["Failed start because MSVCP**100**.dll was not found"](#failed-start-because-msvcpxxxdll-was-not-found)
- ["Failed start because MSVCP**120**.dll was not found"](#failed-start-because-msvcpxxxdll-was-not-found)
- ["Failed start because MSVCP**140**.dll was not found"](#failed-start-because-msvcpxxxdll-was-not-found)
- ["Entry Point Not Found", "The procedure entry point _except1 could not be located in the dynamic link library"](#entry-point-not-found-the-procedure-entry-point-_except1-could-not-be-located-in-the-dynamic-link-library)
- ["api-ms-win-crt-runtime-l1-1-0.dll" missing](#api-ms-win-crt-runtime-l1-1-0dll-missing) 
- ["Application failed to initiate correctly (0xc000001d)"](#application-failed-to-initiate-correctly-0xc000001d)
- ["Not a valid Win32 application (0xc000007b)"](#not-a-valid-win32-application-0xc000007b)
- ["This app can't run on your PC"](#not-a-valid-win32-application-0xc000007b)
- ["Unspecified" or "Windows Update" error (0x80240017)](#unspecified-or-windows-update-error-0x80240017)
- [Avast Antivirus is flagging Cockatrice as a potential threat](#avast-antivirus-is-flagging-cockatrice-as-a-potential-threat)
- ["Unknown Error: -1" message upon login](#unknown-error--1-message-upon-server-login)
- ["Missing Features" error upon login](#missing-features-message-upon-login)
- ["Socket Error: xxx" error messages explained](#socket-error-xxx-error-messages-explained)
- [Cockatrice crashes when I try to save or load a deck](#cockatrice-crashes-when-i-try-to-save-or-load-a-deck)
- [Cockatrice can't load my gtk theme](#cockatrice-cant-load-my-gtk-theme)
- [Menus are not visible on Ubuntu 14.04 when not using Unity](#menus-are-not-visible-on-ubuntu-1404-when-not-using-unity)
- [I have problems with the Interface, some parts/widgets are missing!](#how-to-reset-the-interface-to-default-view)
- [How do I uninstall Cockatrice and all settings (Mac OS X)](#how-do-i-uninstall-cockatrice-and-all-settings-mac-os-x)
- [Cockatrice crashes when I use "Help > Update Cockatrice" or "Cockatrice > Update Cockatrice"](#cockatrice-fails-to-update)
- [Attempting to update causes "Unfortunately there are no packages available for your operating system." and the download link is broken!](#cockatrice-fails-to-update)
- [I own a very old PC and need a 32bit copy of Cockatrice - Where can I download it?](#where-can-i-download-a-32bit-version-of-cockatrice)

## I don't have sounds

Check your settings. Make sure that sounds are enabled. If enabled, check that the sound file location setting is correct. If it's not correct, check for the sound files under Program Files/Cockatrice (on Windows).

On Ubuntu, make sure you have both `libqt5multimedia5` and `libqt5multimedia5-plugins` installed.


## I'm missing images for some cards

Check out [the FAQ wiki page](https://github.com/Cockatrice/Cockatrice/wiki/Frequently-Asked-Questions#some-of-my-cards-dont-have-art) for more info.


## "Failed start because MSVCP{XXX}.dll was not found"

Your installation of windows is missing the Visual C++ runtime libraries required by Cockatrice, or Cockatrice is loading a wrong version of the libraries that has been previously installed by other software.
This can be solved by using the appropriate visual c++ runtime library installer from Microsoft.
You need to download and run the installer version matching the Cockatrice version you're running.

**Read all of the instructions here first!**

If you're running a 64-bit (x86_64) version of Cockatrice, download and run the "vcredist_x64.exe" file.<br>
If you're running a 32-bit (x86) version of Cockatrice, download and run the "vcredist_x86.exe" file.<br>
Most likely you're using the 64-bit version of the app.
If you're unsure on what version of Cockatrice you're trying to run, check the file name of the Cockatrice setup and look if it contains the "x86_64" or "x86" term.


Official downloads from Microsoft:
- `Failed start because MSVCP100.dll was not found` → [Fix "MSVCP**100**.dll"](https://www.microsoft.com/en-us/download/details.aspx?id=5555)<br>
- `Failed start because MSVCP120.dll was not found` → [Fix "MSVCP**120**.dll"](https://support.microsoft.com/en-us/help/3179560/update-for-visual-c-2013-and-visual-c-redistributable-package)<br>
- `Failed start because MSVCP140.dll was not found` → [Fix "MSVCP**140**.dll"](https://www.microsoft.com/en-us/download/details.aspx?id=48145)<br>

>**IMPORTANT:**<br>
>Do not download `.dll` files from any dll download website!<br>
>Not only are the dll files there mostly not up-to-date, but also the source isn’t approved.


## Entry Point Not Found, The procedure entry point _except1 could not be located in the dynamic link library

QT5 requires updated versions of the vcredist package.<br>
[Follow the directions to install MSVPC**120**.dll above.](#failed-start-because-msvcpxxxdll-was-not-found)


## "api-ms-win-crt-runtime-l1-1-0.dll" missing 

You are missing "Visual C++ Redistributable for Visual Studio 2015".<br>
[Follow the directions to install MSVPC**140**.dll above.](#failed-start-because-msvcpxxxdll-was-not-found)
(or [read this](https://www.drivereasy.com/knowledge/api-ms-win-crt-runtime-l1-1-0-dll-missing-error-solved/))


## "Application failed to initiate correctly (0xc000001d)"

This can be caused by a couple of issues.  The first may be your computer processor is missing some instructions needed to run software made with Qt5: you should stick with a Cockatrice version built with Qt4, still compatible with your computer's processor.

Technical details: since version 5.3, the Qt libraries used by Cockatrice are compiled by default with [SSE2](https://en.wikipedia.org/wiki/SSE2) support enabled. More details if needed: [#219](https://github.com/Cockatrice/Cockatrice/issues/219)

The other item that could cause this issue is anti malware applications preventing the cockatrice program from running. If you have a program such as Malware Bytes verify that the cockatrice application is not being blocked from running by your malware application.

## "Not a valid Win32 application (0xc000007b)"
On Windows 10 the message might be **"This app can't run on your PC"**

This is a generic error stating that something went wrong when trying to load Cockatrice or one of the libraries it depends on.

If you're still running an old operating system like Windows XP or a 32 bit version of a newer Windows, the problem could be caused by the fact that you downloaded and tried to run the 64 bit version of Cockatrice.<br>
Check this link (https://support.microsoft.com/en-us/kb/827218) to make sure which version of windows you're running and that the Cockatrice setup file is matching accordingly: <br>

**32 bit** Windows &rarr; Cockatrice(...)**x86** <br>
**64 bit** Windows &rarr; Cockatrice(...)x86 **_64**

[Where to download Cockatrice (32 bit)](#where-can-i-download-a-32bit-version-of-cockatrice)

Once you are sure that the Cockatrice version you're trying to run matches the version of your OS, if you're still getting the same error it could be caused by a missing library.<br>
The most known offender in this case is Microsoft's 
[Visual C++ 2013 redistributable library](https://support.microsoft.com/en-us/help/3179560/update-for-visual-c-2013-and-visual-c-redistributable-package).
From the linked page you need to download `vcredist_x86.exe` for 32 bit Cockatrice or `vcredist_x64.exe` for 64 bit Cockatrice; please ensure you download the file matching your operating system's language.


## "Unspecified" or "Windows Update" error (0x80240017)

See [this question and it's replies](https://answers.microsoft.com/en-us/windows/forum/windows_10-update-winpc/windows-update-error-0x80240017/2d3adf3f-1fe6-49a5-b2d6-bdca5cbb63d9) in the Microsoft community.


## Avast Antivirus is flagging Cockatrice as a potential threat

The Oracle tool incorporates the zlib libraries to handle zip files. At some point someone submitted a profile to avast that also included the zlib libraries, and now anything that uses those same libraries will show as infected, because the zlib dlls will be flagged.


## `Unknown Error: -1` message upon server login

This message can be caused by one of two things:
- **Your Cockatrice client is out of date**<br>
The server you are trying to connect with is requiring you to have a newer Cockatrice client, but your client is too old to understand that, and instead displays the `Error: -1` message.<br>
In this case, you need to **update your client**.

- **The server supports max user limits, but your client doesn't**<br>
The server is trying to tell your client that the maximum user limit has been reached, but your client doesn't understand the message, and displays the `Error: -1` message.<br>
This will no longer occur in the next release of Cockatrice.


## `Missing Features` message upon login

The owner of the server you are trying to connect with is requiring a set of features your client does not have.  In order to connect you will need to upgrade your client. To upgrade, download the most recent client.  Close the current client you have and backup your deck files.  Run the installer for the new client and install the client as you did when originally installing the application.


## `Socket Error: xxx` error messages explained

<kbd>Socket Error: **Connection timed out**</kbd> or <kbd>Socket Error: **Host not found**</kbd><br>
First make sure that you entered all server information correctly. Match the data with our [[Public Servers]] list, especially **host name/address** and **port**!
You can also check if there are any known issues with the server at the moment on the linked server pages, additionally you should check out the server statistics or up time and the server administrator tweets for announcements for example.<br>
Furthermore you should make sure that the server name is resolving to the proper IP address to see if there are any problems with your DNS resolution.
From there work your way down the connection path. For example, next check that you don't have any type of firewall or malware type product preventing inbound/outbound connections to the server your trying to connect to.
Next make sure you're not behind any type of proxy or firewall outside your personal PC or home network. Many places such as schools or work facilities have proxies that prevent lots of port connections outside the usual 80/443 type ports. If that's the case you can try a server which offers connection abilities on these ports.


## Cockatrice crashes when I try to save or load a deck

This is caused in one of two ways.

***First:*** another program is adding an extension to explorer and those are messing up with Qt.
Known offenders are:

- The "Dell Backup and Recovery" software installed on most DELL pcs [(source)](https://bugreports.qt.io/browse/QTBUG-41416)
- Some versions of Dropbox [(source)](https://stackoverflow.com/questions/25270513/qfiledialoggetopenfilename-crashes-when-debugging-apparently-caused-by-projec#25272234)
- Some versions of "Git" [(source)](https://stackoverflow.com/questions/25270513/qfiledialoggetopenfilename-crashes-when-debugging-apparently-caused-by-projec#30528981)

If this is the case, try uninstalling or installing a newer version of the software.

***Second:*** can you try to:
- Close cockatrice
- Browse to Cockatrice's installation folder (Usually `C:\Program Files\Cockatrice` or `C:\Program Files (x86)\Cockatrice`)
- Rename `cockatrice.exe` to `cockatrice2.exe`
- Double click on it in order to run it
- Test if deck loading is working. If this fixes your problem, it's due to some internal windows black magic [(source)](https://bugreports.qt.io/browse/QTBUG-33119)


## Cockatrice can't load my gtk theme

The issue is apparently solved if libgnome package is installed in your system, but there's a way to fix this without having to install it. Edit your ~/.config/Trolltech.conf file and add the following lines

```
[Qt]
style=GTK+
```
Cockatrice is able to load both gtk2 and gtk3 themes.

## Menus are not visible on Ubuntu 14.04 when not using Unity
The package `appmenu-qt5` attempts to make the menus of Qt programs fit with Unity. This causes problems with non-Unity environments. Removing the package fixes the problem:
```
sudo apt-get remove appmenu-qt5
```


## How to reset the interface to default view

Try to select `View > Reset layout` in the menu.


## How do I uninstall Cockatrice and all settings (Mac OS X)

Provided you did not change the default locations, you can delete the following directories/files:
```
/Applications/Cockatrice.app
/Applications/Oracle.app
~/Library/Application Support/Cockatrice/Cockatrice
~/Library/Preferences/com.cockatrice.cockatrice.plist
~/Library/Preferences/com.cockatrice.oracle.plist
~/Library/Preferences/de.cockatrice.Cockatrice.plist
~/Library/Saved Application State/com.cockatrice.cockatrice.savedState
~/Library/Saved Application State/com.cockatrice.oracle.savedState
```


## Cockatrice fails to update

Because of prior implementations of the client update system, it took a couple revisions before we settled on the client update mechanism in place today. That means that older clients may not update properly because they rely on code which no longer functions as expected or download links that no longer exist. [Please download and install the latest release.](https://github.com/Cockatrice/Cockatrice/releases/latest) Once this is installed, you can update your client in the future through the normal process: `Help → Check for Client Updates`.


## Where can I download a 32bit version of Cockatrice?

Because all modern PC's can run 64bit applications for years now, we default the link on our website to the version over 95% of players use on Windows. If you happen to run on old hardware/operating system and your combination is still dependent on 32bit only, we have you covered though!<br>
Check the `Downloads` section of our most recent release [here](https://github.com/Cockatrice/Cockatrice/releases/latest) and download the `x86` installer of Cockatrice.

*A more detailed and technical explanation of why we have to switch to 64bit can be found [on reddit](https://www.reddit.com/r/Cockatrice/comments/7cj5qh/why_no_32_bit_support/).*