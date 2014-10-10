If you're trying to debug Cockatrice, but need to know how to properly log the results, follow the steps below for your proper OS:

# WINDOWS

# MAC OSX
1) Get the location of your `Cockatrice.app` application (usually in `/Applications`)

2) Open `Terminal.app`
* If `Cockatrice.app` is in your `Applications` folder, type ``/Applications/cockatrice.app/Contents/MacOS/cockatrice &> ~/Desktop/Cockatrice.log &``

3) The logs will auto record (to your desktop in this situation) while you use the application and will save once you close `Cockatrice.app`

# LINUX

Run cockatrice from the command line and the logs will be generated to stdout; you can redirect them to a file to upload to the bug tracker if you have problems.