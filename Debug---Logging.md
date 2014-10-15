If you're trying to debug Cockatrice, but need to know how to properly log the results, follow the steps below for your proper OS:

# WINDOWS
1. When compiling protobuf, compile BOTH RELEASE AND DEBUG, this will give you the debug files needed for debugging.
2. In CMAKE set PROTOBUF_LIBRARY_DEBUG to protobuf-2.5.0/protobuf-2.5.0/vsprojects/Debug/libprotobuf.lib
3. To debug the client, in VS switch to DEBUG configuration and build, you will get missing dll errors
4. Navigate to {QT_INSTALLPATH}\{QT_VERSION}\{MSVC_VERSION}\bin

 > Where {QT_INSTALLPATH} is the path were Qt is installed on your PC

 > Where {QT_VERSION} is the Qt version number installed (ie: 5.3)

 > Where {MSVC_VERSION} is the microsoft vc version Qt is compiled for (ie: msvc2010_opengl)

5. Copy all .dll files to {COCKATRICE_SOURCE}\build\cockatrice\Debug folder

 > Where {COCKATRICE_SOURCE} folder is the location you cloned the source to

6. Begin debugging from with in VC.


# MAC OSX
1) Get the location of your `Cockatrice.app` application (usually in `/Applications`)

2) Open `Terminal.app`
* If `Cockatrice.app` is in your `Applications` folder, type ``/Applications/cockatrice.app/Contents/MacOS/cockatrice &> ~/Desktop/Cockatrice.log &``

3) The logs will auto record (to your desktop in this situation) while you use the application and will save once you close `Cockatrice.app`

# LINUX

Run cockatrice from the command line and the logs will be generated to stdout; you can redirect them to a file to upload to the bug tracker if you have problems.