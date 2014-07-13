# How to solve common Cockatrice problems.

## "Failed start because MSVCP100.dll was not found"

Your installation of windows is missing the `vc_redist` package required by Cockatrice.

This can be solved for 32bit installs using the [installer from Microsoft](http://www.microsoft.com/en-us/download/details.aspx?id=5555). More details if needed: [#160](https://github.com/Daenyth/Cockatrice/issues/160)

## I don't have sounds using the Summer Magic client release.

There's a bug in the installer. Sounds can be enabled by changing your settings to point to the install location (Inside Program Files\Cockatrice on windows)