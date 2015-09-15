# Introduction

This page explains how to customize the visual aspect of Cockatrice.
Since september 2015 Cockatrice is able to load a visual "theme" that defines a custom look (colors, fonts, sizes..) and custom images.

# What is a theme?

A Cockatrice theme is just a folder containing a style sheet (css) and the custom resources (images).
Some basic themes are already bundled with Cockatrice inside the "themes" directory, typically placed in:
* Windows: _c:\program files (x86)\cockatrice\themes_
* Linux: _/usr/share/cockatrice/themes_ or _/usr/local/share/cockatrice/themes_
* Mac OSX: _Cockatrice.app/Contents/Resources/themes_

Additionally, Cockatrice loads up any theme available in the "themes" subfolder inside the user profile's directory, , typically placed in:
* Windows: _c:\Users\username\AppData\Local\Cockatrice\Cockatrice\themes_
* Linux: _/home/username/.local/share/data/Cockatrice/Cockatrice/themes_
* Mac OSX: _/Users/username/Library/Application\ Support/Cockatrice/Cockatrice/themes_

# How to create a theme?

First locate the "themes" subfolder in your user's profile directory; if the directory doesn't exists yet, just create it. 
Then create a new folder inside the "themes" directory and name it after you chosen theme name. This will be the base directory containing all the files that make up your theme.

# The style sheet file

Inside your theme's folder you can create a text file named "style.css" containing css code (https://wikipedia.org/wiki/Cascading_Style_Sheets) that changes the Cockatrice aspect.
As an example, adding the following code will set Cockatrice to only use 14pt bold text:
```
* {
    font: bold 14px;
}
```
You can see more examples in the Qt documentation: http://doc.qt.io/qt-4.8/stylesheet-examples.html

# Customizing images

In order to customize the images used by Cockatrice, just add them inside your theme respecting the correct names for each image. If an image is not found in your theme, the default image bundled in Cockatrice will be used, so you only need to add the images that you want to customize.

You can add the image using any format that Cockatrice is able to "load" on you pc. Typically PNGs, JPGs or SVGs should be the more preferable formats.

# The long list of all images

Related images are grouped in subfolders.

Main folder:
* cardback - card back
* hand -  card in hand
* hr - an horizontal line used in the deck print
* cockatrice - the application icon

"config" folder - icons used in the settings page

"counters" folder - different colors counters

"countries" folder - all the countries flags

"genders" folder - gender icons

"icons" folder - generic icons used in the interface

"phases" folder - phases icons used in game

"replay" folder - special icons used in replay

"userlevels" folder - pawns icons used in the userlist