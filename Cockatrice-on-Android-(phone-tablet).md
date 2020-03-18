Hello everybody, this is probably the first thing I've ever contributed to the internet, so here goes.
Please excuse my lack of knowledge on how to format all this.

To start with you will need:
* A device running Android 7 or later (all I had to test on....)
* Active WiFi connection
* Between 1.5 - 3GB free space to play with; you're gonna need it. Plus space to save the images for your cards
* Patience....this will take the better part of 3 or 4 hours depending on your device CPU.
* The ability to copy commands without typos into a Linux terminal

Here's how this works!
Android is essentially Linux on an ARM device.  So there's been plenty of development in the ARM space
for what we need, which isn't much really, just some repositories and a bit of code and we'll have you 
running cockatrice on your smartphone in no time.

To start, download Termux, a terminal emulator or shell with which we will run our linux box on our device.
Then download your favorite VNC viewer of choice from the Play Store
***

Next, you need to get Linux on your device any way you like it; for me, I used AndroNix to download Debian.  This is where you have the freedom to choose what distro you are familiar with, but as a proof of concept, I used Debian.  AndroNix basically copies the necessary text to a clipboard, which you then run inside Termux, thus downloading the basic Debian FileSystem.  For me, at 1MB/s it took 2 mins or so.  It then decompresses the .tar.xz file into a useable file system.

For me, the next step was to startup this Linux via './start-debian.sh'

If all goes well, you are greeted with the bash prompt 'root@localhost:~#'
Now the nitty-gritty.  We need a bunch of things to make this work, but a GUI would be nice so I used LXDE, again copying code from AndroNix.  It downloads everything it needs for a GUI and at 1MB/s it takes about 15 minutes.

At some point you will be prompted to input your keyboard settings, this can be region specific.
It will then "Get" a bunch of stuff downloaded and unpacked
Eventually you will get to this screen saying, you can run a vnc server

I'm building this in real time while updating this wiki